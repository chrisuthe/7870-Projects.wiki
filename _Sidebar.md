### [UIS7870 Head Units](Home)

**Getting started**
1. [The Unit](1-The-Unit)
2. [Getting Access](2-Getting-Access)

**The protocol**

3. [What Draws the Bar](3-What-Draws-the-Bar)
4. [The IPC Framework](4-The-IPC-Framework)
5. [Climate Data Codes](5-Climate-Data-Codes)
6. [Sending Commands](6-Sending-Commands)

**Building on it**

7. [Screen Space](7-Screen-Space)
8. [Root](8-Root)
9. [Method and Mistakes](9-Method-and-Mistakes)

**Going further**

10. [Beyond Climate](10-Beyond-Climate)
11. [Raw Frame Stream](11-Raw-Frame-Stream)

**Under the frames**

15. [The Decoder Box Protocol](15-The-Decoder-Box-Protocol)
16. [OBD, CAN & Home Assistant Telemetry](16-OBD-CAN-and-Home-Assistant-Telemetry)

**Design handoff**
12. [System Navigation Design](12-System-Navigation-Design)

**Doing it yourself**
13. [Installing a Bar Replacement](13-Installing-a-Bar-Replacement)
14. [Supported Vehicles](14-Supported-Vehicles)

---

**Built with this**
- [wk2-climate](https://github.com/chrisuthe/wk2-climate) — a working
  replacement bar and climate panel

---

**Repo**
- [Code](https://github.com/chrisuthe/7870-Projects)
- [HU Probe](https://github.com/chrisuthe/7870-Projects/tree/main/probe)
- [Scripts](https://github.com/chrisuthe/7870-Projects/tree/main/scripts)
- [Data tables](https://github.com/chrisuthe/7870-Projects/tree/main/data)

---

**Quick reference**

| | |
|---|---|
| bind | `com.syu.ms.toolkit` |
| module | `7` = canbus |
| write | `cmd(6, {1, N})` |
| temp L | read `27` · write `4`/`5` |
| fan | read `21` · write `6`/`7` |
| A/C | read `11` · write `1` |
| ⚠ power off | write `16` |
| volume | mod `4` · `cmd(0,{-1})` |
| raw frames | mod `7` · read `1019` |
