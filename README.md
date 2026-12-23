# CN: Computer Networks FA-2, "The Network Performance Quest" (NS-2.35)

Three wireless access technologies simulated in NS-2.35, each with five scenarios: normal, increased users, high traffic, users + traffic, and failure. The repository holds the traces, the measured results, 300 DPI graphs and 43 genuine NAM and terminal screenshots.

| Mission | Model |
|---|---|
| 1 CDMA | **CDMA-inspired** model (NS-2.35 has no native CDMA): Walsh-Hadamard code channels, shared medium, base station, multiple-access-interference error model |
| 2 GSM | **GSM-inspired** TDMA cell on the **native** ns-2 `Mac/Tdma` (measured time-slot allocation) |
| 3 ESS | **Native IEEE 802.11** ESS: 2 BSS, 2 APs, wired distribution system and server; wired-cum-wireless with hierarchical addressing |

| Path | Contents |
|---|---|
| `FA2_Network_Performance/` | Complete project: Tcl, Python and AWK sources, `.tr` and `.nam` traces, results, graphs, screenshots, logs, setup/run/capture scripts. See its `README.md` and `VALIDATION.md`. |
| `FA2_Report_Ready_Pack/` | Self-contained evidence pack for writing the report. Start with `REPORT_GENERATION_CONTEXT.md`. |
| `FA2_Lab_Kit/` | Small kit to run the three missions on **Kali Linux or Windows (WSL2)**: the mission code, `install_ns2.sh`, `run.sh`, `run_windows.bat`, `nam.sh`, and a check against the reference results. See its `README.md`. |
| `FA2_Lab_Kit.zip` | ZIP of `FA2_Lab_Kit/`, for copying to a lab PC |
| `Presentation/Build_Your_Own_Network_NS2.pptx` | 8-slide editable presentation (16:9, two slides per team member, speaker notes), built from the screenshots, graphs and measured results above. Uses the free Space Grotesk and Inter fonts. |
| `FA2_Complete_Project.zip` | ZIP of `FA2_Network_Performance/` |
| `FA2_Screenshots.zip` | The 43 screenshots, renamed by mission, with `INDEX.md` |
| `FA2_Report_Ready_Pack.zip` | ZIP of `FA2_Report_Ready_Pack/` |

To reproduce, run these from `FA2_Network_Performance/` on Ubuntu:

```bash
./setup.sh
```
```bash
./run_all.sh
```
```bash
./capture_screenshots.sh
```
