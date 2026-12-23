# SONiC Port Breakout: Design, Components and Port-Change Monitoring

This document explains how Dynamic Port Breakout (DPB) works in SONiC:
- which files describe breakout;
- which component writes which Redis table when a port is broken out;
- how another process can watch port changes;
- whether anything (pmon, the platform API) already reacts, for example to
  program a CPLD.

Source references are paths in `sonic-buildimage/src/`. They were checked against
the Marvell `marvell-sonic-buildimage` tree used for the Accton ECS5550/ECS4655 work.

---

## 1. Standard mechanism or vendor-specific?

Breakout is a **standard SONiC mechanism**. The vendor only supplies data and an
ASIC SAI that supports it.

| Piece | Owner | Content |
|---|---|---|
| `platform.json` → `interfaces` | platform vendor (device folder) | per physical port: `lanes`, `index`, `breakout_modes` |
| `<HWSKU>/hwsku.json` | platform vendor | `default_brkout_mode` per port at first boot |
| `config interface breakout` CLI, `ConfigMgmtDPB` | SONiC (sonic-utilities) | validates and writes CONFIG_DB |
| portmgrd, orchagent (PortsOrch), syncd | SONiC (sonic-swss, sonic-sairedis) | applies the change to the ASIC |
| SAI `create_port` / `remove_port` at run time | ASIC vendor | must be supported |
| ASIC config (Marvell ASK-L1/Board XML, Broadcom `.config.bcm`) | ASIC/platform vendor | must allow every lane/speed combination used |
| `media_settings.json` | platform vendor | SerDes settings per speed and lane count |

Example `platform.json` entry (from `device/marvell/x86_64-marvell_db98cx8522_10cc-r0`):

```json
"Ethernet0": {
    "index": "1,1,1,1,1,1,1,1",
    "lanes": "0,1,2,3,4,5,6,7",
    "breakout_modes": {
        "2x100G": ["Eth1/1", "Eth1/2"],
        "8x25G[10G,1G]": ["Eth1/1", "Eth1/2", "Eth1/3", "Eth1/4",
                          "Eth1/5", "Eth1/6", "Eth1/7", "Eth1/8"]
    }
}
```

- `index`: the front-panel port number for each lane; every sub-port gets this index.
- Mode syntax: `<count>x<speed>[<other speeds>]`, for example `4x25G[10G]`.
- The names in the list are the **aliases** of the sub-ports.
- Sub-port names are the parent's number plus the lane offset
  (`sonic-config-engine/portconfig.py`, `BreakoutCfg`). Each sub-port also gets
  `subport=1..n`, and `fec=rs` when the speed per lane is 50G or more. For
  4x25G on `Ethernet0` (lanes 0–3) the ports are `Ethernet0`, `Ethernet1`,
  `Ethernet2` and `Ethernet3`. For 2 lanes each they are `Ethernet0` and
  `Ethernet2`. Parent ports therefore need gaps in their numbering. If
  `Ethernet24` (4 lanes) is followed directly by `Ethernet25`, the 100G port
  `Ethernet24` can't be broken out.

`hwsku.json`:

```json
{ "interfaces": { "Ethernet0": { "default_brkout_mode": "1x400G" } } }
```

At first boot, `sonic-cfggen` builds the `PORT` and `BREAKOUT_CFG` tables in
CONFIG_DB from `platform.json` + `hwsku.json` (instead of `port_config.ini`).

---

## 2. What happens on `config interface breakout`

```
sudo config interface breakout Ethernet0 4x25G[10G]
```

| # | Component | Reads | Writes | Source |
|---|---|---|---|---|
| 1 | `config` CLI | `platform.json`, `hwsku.json`, CONFIG_DB `BREAKOUT_CFG` | – | `sonic-utilities/config/main.py` (`breakout`) |
| 2 | `ConfigMgmtDPB.breakOutPort()` | CONFIG_DB, YANG models | – (validates; finds dependencies such as VLAN members, ACLs, buffers) | `sonic-utilities/config/config_mgmt.py` |
| 3 | `ConfigMgmtDPB` | | CONFIG_DB: sets old ports `admin_status=down`, then **deletes** `PORT\|Ethernet0` (and, with `-f`, its dependencies) | `_shutdownIntf`, `writeConfigDB` |
| 4 | portmgrd (swss) | CONFIG_DB `PORT` | APPL_DB `PORT_TABLE` delete | `sonic-swss/cfgmgr/portmgr.cpp` |
| 5 | orchagent `PortsOrch` | APPL_DB `PORT_TABLE` | ASIC_DB (remove host interface, counters, queues, `remove_port`) | `sonic-swss/orchagent/portsorch.cpp` (`deInitPort`, `removePort`) |
| 6 | syncd | ASIC_DB | SAI `remove_port` in the ASIC; the kernel netdev `Ethernet0` is removed | `sonic-sairedis/syncd` |
| 7 | `ConfigMgmtDPB` | ASIC_DB | waits up to 60 s until the old port OIDs are gone | `_verifyAsicDB` |
| 8 | `ConfigMgmtDPB` | | CONFIG_DB: **adds** `PORT\|Ethernet0..3` (lanes, speed, alias, index) and default config | `writeConfigDB(addConfigtoLoad)` |
| 9 | `config` CLI | | CONFIG_DB `BREAKOUT_CFG\|Ethernet0` → `brkout_mode=4x25G[10G]` | `config/main.py` |
| 10 | portmgrd → orchagent → syncd | | APPL_DB `PORT_TABLE` set → ASIC_DB `create_port` + host interface → new netdevs `Ethernet0..3` | as above |
| 11 | portsyncd (`linksync`) | kernel netlink `RTM_NEWLINK` / `RTM_DELLINK` | **STATE_DB `PORT_TABLE\|EthernetX`**: `state=ok`, `netdev_oper_status`, `admin_status`, `mtu`; deleted on `RTM_DELLINK` | `sonic-swss/portsyncd/linksync.cpp` |
| 12 | orchagent `PortsOrch` | SAI port-state notifications | **APPL_DB `PORT_TABLE\|EthernetX` `oper_status`**; STATE_DB `PORT_TABLE` fields such as `supported_speeds`, `host_tx_ready` | `portsorch.cpp` |

So for "who updates the port status in Redis":

| Table | Field | Writer |
|---|---|---|
| CONFIG_DB `PORT` | configuration (lanes, speed, admin_status, …) | CLI / `ConfigMgmtDPB` |
| CONFIG_DB `BREAKOUT_CFG` | `brkout_mode` | CLI, after a successful breakout |
| APPL_DB `PORT_TABLE` | config copy for orchagent | portmgrd |
| APPL_DB `PORT_TABLE` | `oper_status` (link up/down) | orchagent (PortsOrch) |
| STATE_DB `PORT_TABLE` | `state=ok` (netdev exists), `netdev_oper_status`, `mtu`, `admin_status` | portsyncd |
| STATE_DB `PORT_TABLE` | `supported_speeds`, `host_tx_ready`, link-training state | orchagent (PortsOrch) |
| ASIC_DB `ASIC_STATE:SAI_OBJECT_TYPE_PORT` | SAI port objects | orchagent via sairedis |
| COUNTERS_DB `COUNTERS_PORT_NAME_MAP` | name → port OID | orchagent |
| STATE_DB `TRANSCEIVER_*` | transceiver info/DOM per logical port | xcvrd (pmon) |

Other swss daemons react to the STATE_DB `PORT_TABLE` entries (`state=ok`):
intfmgrd, buffermgrd, teammgrd, sflowmgrd and others wait for them before using
a new port.

---

## 3. What already reacts to breakout in pmon

| Daemon | Watches | Does on breakout | Source |
|---|---|---|---|
| **xcvrd** | CONFIG_DB `PORT` (and STATE_DB `PORT_TABLE` `host_tx_ready`) | Builds `PortChangeEvent` `PORT_ADD` / `PORT_REMOVE`; updates its logical↔physical port map; deletes/creates `TRANSCEIVER_*` entries for the sub-ports; re-applies SerDes settings from `media_settings.json` per sub-port (lane count); the CMIS manager re-selects the module application / data path for CMIS modules (e.g. 400G → 4x100G) | `sonic-platform-daemons/sonic-xcvrd/xcvrd/xcvrd_utilities/port_event_helper.py`, `xcvrd.py` (`on_port_config_change`), `cmis/cmis_manager_task.py`, `sff_mgr.py` |
| **ledd** | APPL_DB `PORT_TABLE` `oper_status` | Calls the platform plugin `led_control.port_link_state_change(port, state)`. It counts sub-ports per front-panel port (LED on when all sub-ports are up). Its port list is built **at start-up**: ports created by a later breakout are ignored until ledd restarts (`docker exec pmon supervisorctl restart ledd`). | `sonic-platform-daemons/sonic-ledd/scripts/ledd` |
| psud, thermalctld, syseepromd, pcied | – | nothing | |

**The platform API (`sonic_platform`) has no breakout hook.** Nothing in pmon
calls the platform code when a port's breakout mode changes. Per-cage functions
(presence, reset, low-power mode, TX disable) are per physical port, so
breakout normally doesn't need the CPLD at all. If your hardware does need it,
for example a CPLD register that selects the LED layout or a lane mux for each
cage, you have to add the hook yourself (section 5).

---

## 4. How another process can watch port changes

### 4.1 From the command line

```
# config changes (breakout writes PORT and BREAKOUT_CFG)
redis-cli -n 4 psubscribe '__keyspace@4__:PORT|*' '__keyspace@4__:BREAKOUT_CFG|*'

# port appears/disappears in the kernel (portsyncd), STATE_DB
redis-cli -n 6 psubscribe '__keyspace@6__:PORT_TABLE|*'

# link up/down, APPL_DB
redis-cli -n 0 psubscribe '__keyspace@0__:PORT_TABLE:*'

# current state
show interfaces breakout
redis-cli -n 4 hgetall 'BREAKOUT_CFG|Ethernet0'
redis-cli -n 6 hgetall 'PORT_TABLE|Ethernet0'
```

Keyspace notifications are enabled in SONiC's redis (`notify-keyspace-events AKE`,
set in `dockers/docker-database`). Database numbers: APPL_DB 0, ASIC_DB 1,
COUNTERS_DB 2, CONFIG_DB 4, STATE_DB 6. Separators: CONFIG_DB and STATE_DB use
`|`, APPL_DB uses `:`.

### 4.2 In a program (recommended)

Use `swsscommon.SubscriberStateTable`, the same way xcvrd and ledd do. It
delivers `SET` / `DEL` operations with the fields, and reads the existing
entries first.

```python
#!/usr/bin/env python3
from swsscommon import swsscommon

cfg = swsscommon.DBConnector("CONFIG_DB", 0)
state = swsscommon.DBConnector("STATE_DB", 0)

sel = swsscommon.Select()
brk = swsscommon.SubscriberStateTable(cfg, "BREAKOUT_CFG")   # mode changes
prt = swsscommon.SubscriberStateTable(state, "PORT_TABLE")   # port created/removed (state=ok)
sel.addSelectable(brk)
sel.addSelectable(prt)

while True:
    rc, _ = sel.select(1000)
    if rc != swsscommon.Select.OBJECT:
        continue
    for tbl, name in ((brk, "BREAKOUT_CFG"), (prt, "PORT_TABLE")):
        while True:
            key, op, fvs = tbl.pop()
            if not key:
                break
            print(name, key, op, dict(fvs))
            # e.g. BREAKOUT_CFG Ethernet0 SET {'brkout_mode': '4x25G[10G]'}
            #      PORT_TABLE Ethernet1 SET {'state': 'ok', ...}
            #      PORT_TABLE Ethernet0 DEL {}
```

Which table to watch:

| You need to know | Watch |
|---|---|
| the new breakout mode of a physical port | CONFIG_DB `BREAKOUT_CFG` (written last, only after success) |
| configured ports added or removed | CONFIG_DB `PORT` |
| the port really exists (ASIC port + netdev created) | STATE_DB `PORT_TABLE`, `state=ok` |
| link up/down | APPL_DB `PORT_TABLE` `oper_status` |

`BREAKOUT_CFG` plus STATE_DB `PORT_TABLE` is the most reliable pair. The first
says what was requested, the second that the ports now exist in the ASIC and
the kernel.

---

## 5. Adding a CPLD (or other platform) action on breakout

Because there is no platform-API hook, choose one of these:

| Option | How | Pros / cons |
|---|---|---|
| **A. Small platform service** (recommended) | A daemon in the platform package (`<board>/scripts/`, plus a systemd unit in `<board>/service/`, or a supervisord program in pmon). It subscribes to `BREAKOUT_CFG` and STATE_DB `PORT_TABLE` as in §4.2 and writes the CPLD through `sonic_platform`. At start-up it reads the current `BREAKOUT_CFG` once and applies it, so the CPLD is right after a reboot. | Platform-only change, no SONiC patch. Runs after the change (seconds). |
| B. Patch xcvrd | Call a new platform method from `on_port_config_change` / `PORT_ADD`. | xcvrd already knows the logical↔physical map. But it's a change to a common daemon that has to be kept across SONiC upgrades or upstreamed. |
| C. ledd `led_control` plugin | Only receives link up/down per port. | Fine for LEDs. It doesn't see breakout itself, and it ignores new sub-ports until ledd restarts. |

Points to get right in option A:
- **Ordering**: the CLI deletes the old ports, waits for ASIC_DB, then adds the
  new ones, and writes `BREAKOUT_CFG` at the end. Program the CPLD on
  `BREAKOUT_CFG` `SET` (mode known), or when all expected sub-ports reach
  `state=ok`. If the CPLD has to be set **before** the ASIC creates the new
  ports, react to the `DEL` of the old `PORT` entries in CONFIG_DB instead, and
  read the target mode from `platform.json`.
- **Mapping**: map the port name to the physical cage with `index` from
  `platform.json`, or with `sonic_py_common.port_util` / xcvrd's port mapping.
  Don't parse the number out of the name.
- **Start-up**: apply the saved `BREAKOUT_CFG` once at start, because
  SubscriberStateTable replays existing keys as `SET`.
- **Locking**: use the same CPLD access lock as the rest of your platform code
  (pmon daemons and other services write the same CPLD).

---

## 6. Checklist for a platform that supports breakout

- [ ] `platform.json` `interfaces` with `lanes`, `index`, `breakout_modes` for every breakout-capable port.
- [ ] `hwsku.json` with `default_brkout_mode` for every port.
- [ ] Port names with gaps so sub-port names don't clash.
- [ ] ASIC config (Marvell ASK-L1/Board XML, Broadcom config) that allows every lane/speed used.
- [ ] SAI supports `create_port`/`remove_port` at run time (ask the ASIC vendor; test it).
- [ ] `media_settings.json` entries per speed and lane count.
- [ ] Transceivers: CMIS modules switch application per mode (xcvrd does this); check non-CMIS breakout cables.
- [ ] LEDs: check `led_control` with sub-ports; restart ledd after a breakout, or handle LEDs in a platform service.
- [ ] CPLD actions, if any, in a platform service (§5).
- [ ] Test: `config interface breakout` for each mode and back; `show interfaces status`; link up on each sub-port; `config save` and reboot.

## 7. Accton boards

| Board | Breakout | Notes |
|---|---|---|
| ECS4655-30T/30P/54T/54P | none | Copper ports are fixed, and SFP28 is single-lane. No `interfaces` section is needed. |
| ECS5550-30X | possible on the 6 × 100G QSFP28 (4x25G, 4x10G) | Not set up yet: needs QSFP28 names with gaps (e.g. `Ethernet24`, `Ethernet28`, …), `platform.json` `interfaces`, `hwsku.json`, and confirmation that the ECS5550 SAI and its L1 XML support the modes. |
