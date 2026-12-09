# ICS/Modbus - Claus for Concern

![59 ICS/Modbus - Claus for Concern](../assets/ICS-modbus-aoc2025-g3m6n9b1v4.jpg)

- **Room:** https://tryhackme.com/room/ICS-modbus-aoc2025-g3m6n9b1v4
- **Difficulty:** Medium
- **Duration:** 60 min
- **Type:** Advent of Cyber 2025 — Day 19: identifying and safely remediating a compromised industrial control system over Modbus TCP
- **Creator:** Not stated on the room page
- **Official description:** "Learn to identify and exploit weaknesses in ICS systems."

## Learning objectives

- How SCADA (Supervisory Control and Data Acquisition) systems monitor industrial processes.
- What PLCs (Programmable Logic Controllers) do in automation.
- How the Modbus protocol enables communication between industrial devices.
- How to identify compromised system configurations in industrial systems.
- Techniques for safely remediating compromised control systems.
- Understanding protection mechanisms and trap logic in ICS environments.

## Tools used

Nmap for service enumeration, a web browser for the CCTV/HMI feed on port 80, and Python 3 with `pymodbus==3.6.8` (preinstalled on the AttackBox) to talk to the PLC over Modbus TCP. No credentials exist to steal — Modbus has no authentication, which is the whole problem.

## Diagrams

### SCADA, PLC, and the unauthenticated wire between them

```mermaid
flowchart LR
    A[Sensors and actuators\nthe physical process] --> B[PLC\nthe control logic]
    B --> C[HMI / CCTV feed\nport 80, watch only]
    D[Attacker or responder\nModbus TCP client] -->|port 502\nno authentication| B
    B --> E[Drone delivery\nsorting and loading]
```

*Diagram: the web interface only monitors; whoever speaks Modbus to port 502 controls the process. Diagram created for this writeup.*

### The trap, and the safe order around it

```mermaid
flowchart TD
    A[Compromised PLC\nHR0=1 eggs, C11=True] --> B{Change HR0\nwhile C11=True?}
    B -->|Yes| C[C15 arms, 30-second countdown]
    C --> D[C12 emergency dump\nHR1=10 ocean dump]
    B -->|No — disable C11 first| E[C11=False]
    E --> F[HR0=0 Christmas gifts]
    F --> G[C10=True inventory check]
    G --> H[C13=True audit logging]
    H --> I[C14=True Christmas restored]
```

*Diagram: order is safety in ICS — disarm the protection before touching the value it guards. Diagram created for this writeup.*

## Methodology

The story: TBFC's drone delivery system delivered a chocolate bunny where a teddy bear was expected — same weight, same dimensions, wrong item. King Malhare's Eggsploit has reconfigured the delivery PLC. The maintenance register map is the key document:

- **HR0** Package Type: `0` Christmas Gifts, `1` Chocolate Eggs, `2` Easter Baskets
- **HR1** Delivery Zone: `1`–`9` normal, `10` ocean dump
- **HR4** System Signature: default `100`
- **C10** Inventory Verification, **C11** Protection/Override, **C12** Emergency Dump, **C13** Audit Logging, **C14** Christmas Restored, **C15** Self-Destruct
- The warning, underlined: never change HR0 while C11 is True — it triggers a countdown.

### 1. Introduction

**Answer — "The clock is ticking, investigator. Christmas is hanging by a thread, and only you can pull it back from the brink.": No answer needed — checkbox.**

### 2. SCADA (Supervisory Control and Data Acquisition)

SCADA systems supervise industrial processes: sensors and actuators are the eyes and hands, PLCs execute the automation logic, and monitoring interfaces show operators what is happening. The devices talk over protocols designed decades ago for isolated networks — Modbus being the classic example, with no authentication or encryption built in.

**Answer — "What port is commonly used by Modbus TCP?": `502`**

### 3. PLC & Modbus Protocol

Modbus exposes two kinds of data used here: holding registers (16-bit read/write values, HR0–HR4) and coils (single-bit read/write flags, C10–C15). Any client that can reach the PLC can read and write them.

**Answer — "Now that you understand how the system works, the mission is yours, hack it back and save Christmas!": No answer needed — checkbox.**

### 4. Practical — enumerate, read, remediate in order

Enumerate the machine first:

```bash
nmap -sV -p 22,80,502 MACHINE_IP
```

Port 80 is the CCTV/HMI feed — eggs being sorted and loaded, status "Compromised". Port 502 is the PLC itself. Keep the feed open at `http://MACHINE_IP` to watch the physical effect of each change, then connect with PyModbus (unit ID `1`, no credentials):

```python
from pymodbus.client import ModbusTcpClient

client = ModbusTcpClient('MACHINE_IP', port=502)
client.connect()

registers = client.read_holding_registers(address=0, count=5, slave=1)
hr0, hr1, hr2, hr3, hr4 = registers.registers

coils = client.read_coils(address=10, count=6, slave=1)
c10, c11, c12, c13, c14, c15 = coils.bits[:6]
```

The compromised state reads back as: HR0 `1` (chocolate eggs selected), HR1 `5` (normal zone), HR4 `666` (Eggsploit signature instead of the default `100`), C10 `False` (inventory verification off — blind operation), C11 `True` (protection armed), C12 `False`, C13 `False` (audit logging off), C14 `False`, C15 `False`.

**Respect the trap.** Changing HR0 while C11 is True arms C15, starts a 30-second countdown, then fires the C12 emergency dump with HR1 forced to `10`, the ocean-dump zone. In ICS, the wrong order does physical damage — so the remediation disables the protection first:

```python
# 1. Disable protection FIRST
client.write_coil(11, False, slave=1)
# 2. Restore Christmas gifts
client.write_register(0, 0, slave=1)
# 3. Re-enable inventory verification
client.write_coil(10, True, slave=1)
# 4. Re-enable audit logging
client.write_coil(13, True, slave=1)
```

Run it with `python3 restore_christmas.py`, then verify: HR0 back to `0`, C14 `True` (Christmas restored, auto-set when the configuration is correct), C12 and C15 still `False`. HR1 needs no change — `5` is already a normal zone — and HR4 stays as evidence of the compromise rather than part of the restoration.

The flag is stored across holding registers from address `20`, each register holding two ASCII bytes:

```python
flag_result = client.read_holding_registers(address=20, count=12, slave=1)
flag_bytes = []
for reg in flag_result.registers:
    flag_bytes.append(reg >> 8)
    flag_bytes.append(reg & 0xFF)
flag = ''.join(chr(b) for b in flag_bytes if b != 0)
print(flag)
client.close()
```

**Answer — "What's the flag?": `THM{eGgMas0V3r}`**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | The clock is ticking, investigator. Christmas is hanging by a thread, and only you can pull it back from the brink. | No answer needed — checkbox |
| 2 | What port is commonly used by Modbus TCP? | `502` |
| 3 | Now that you understand how the system works, the mission is yours, hack it back and save Christmas! | No answer needed — checkbox |
| 4 | What's the flag? | `THM{eGgMas0V3r}` |
| 4 | If you enjoyed today's room, feel free to check out our OT challenge: Industrial Intrusion | No answer needed — checkbox |

Note: 5 entries (4 tasks) — 2 scored questions plus 3 no-answer items. The flag is corroborated by multiple walkthroughs, including terminal output from the restoration script. The full remediation order matters: a shortened solver that only disables C11 and resets HR0 skips the C10 and C13 restoration steps the room requires. The `slave=1` argument matches the room's pinned `pymodbus==3.6.8`; newer versions may name the parameter differently. Difficulty Medium and 60 minutes are from the completed-rooms card.

## Key takeaways

- **Modbus has no authentication** — reachability is authority; anyone who can reach port 502 can reconfigure the process.
- **The HMI watches, the PLC decides** — fixing the web view fixes nothing; control lives in registers and coils.
- **Read before you write** — the register map plus a full state read turned a mystery malfunction into a precise diagnosis: HR0 `1`, HR4 `666`, C10 and C13 off, C11 armed.
- **Order is safety** — disabling the protection coil before changing the guarded register is the difference between remediation and triggering the trap.
- **Restore the defences, not just the value** — inventory verification and audit logging were part of the fix, not optional extras.
- **Verify the physical state** — C14 true, dump and self-destruct false, and the CCTV feed showing gifts again closed the loop.

## Sources

- Official room: https://tryhackme.com/room/ICS-modbus-aoc2025-g3m6n9b1v4
