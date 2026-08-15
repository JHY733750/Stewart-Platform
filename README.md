# Stewart Platform — Physical Hardware-in-the-Loop Simulation (HILS)

A physically closed-loop HILS testbed: **X-Plane** simulates a vehicle's attitude, a
**6-DOF Stewart platform** reproduces that motion in the real world, and a **real PX4
flight controller (Pix32 v6)** mounted on the platform feels the motion through its own
IMU. The controller's attitude estimate is fed back into X-Plane, closing the loop.

Unlike conventional HILS — where the flight controller only receives *simulated* sensor
data — here a real FC and IMU experience real physical motion, giving more realistic
closed-loop behaviour within the platform's mechanical limits.

> Built for a demo + quantitative results (tracking error, latency, limitations) presented
> at the **KSAS (Korean Society for Aeronautical & Space Sciences) Spring Conference**.

<p align="center">
  <img src="docs/img/Assembly.png" alt="Stewart platform CAD assembly" width="620"><br>
  <em>6-servo Stewart platform (CAD)</em>
</p>

<p align="center">
  <img src="docs/img/PX4_on_STP.jpg" alt="PX4 flight controller mounted on the platform" width="360"><br>
  <em>The actual rig: a flying-wing airframe + PX4 FC mounted on the platform</em>
</p>

## How the loop works

```
X-Plane ──UDP──▶ Host ──USB serial──▶ Stewart MCU (ESP32) ──▶ platform moves
   ▲                                                                │
   │                                                                ▼
   └──UDP (control surfaces) ◀── Host ◀── MAVLink/USB ◀── PX4 IMU senses real motion
```

1. X-Plane streams simulated attitude/motion to the host over UDP.
2. The host commands the Stewart platform pose over USB serial → the platform moves.
3. The mounted PX4's IMU senses the real motion and estimates attitude.
4. PX4 streams its attitude estimate back to the host over MAVLink.
5. A host-side PID computes control-surface commands and injects them into X-Plane.

**Scope & limits:** attitude range is bounded by the mechanism; aerodynamic forces are not
physically reproduced. This *complements*, rather than replaces, conventional HILS.

## Repository layout

| Path | What's inside |
|---|---|
| `firmware/main/` | ESP32 Stewart-platform firmware (`main.ino`, `geometry.h`) — inverse kinematics + servo PWM |
| `firmware/arduinoReceive/` | Serial-receive sketch + notes |
| `host/` | Python host: `hils_host.py` (the integrated single-process host), `postprocess_run.py`, `tracking_error_tester.py`, `Pixhawk_Interface.py` |
| `analysis/` | Geometry/reachability + latency tools: `actuation_range.py`, `plot_rot_boundary_interactive.py`, `coordinate_generator.py`, `calc_latency_stats_logs5_9.py` |
| `matlab/` | Optional Simulink integration path (`XplaneControlInterface.slx`) |
| `results/` | Tracked input data: rotation-boundary sweep (`.npz`) + LUT (`.csv`) |
| `docs/` | Full spec (`project_spec.md`), geometry (`coordinates.md`), accuracy notes |
| `paper/`, `presentation/` | Figure-generation scripts and figures |

> Note: `postprocess_run.py` and `tracking_error_tester.py` live under `host/` (not
> `analysis/`) because they import from `hils_host.py`; keeping them together avoids a
> cross-package import. Run Python scripts from the repository root.

## Quickstart

```bash
# 1) Install dependencies (Python 3.8 used for the reported datasets)
pip install -r requirements.txt

# 2) Run the integrated host with the baseline "trim transition" scenario
#    (holds pitch at 0deg, steps to +5deg, returns to 0deg, then exits with logs)
python host/hils_host.py --scenario trim-transition \
    --scenario-warmup-s 10 --scenario-hold-s 10 --scenario-step-pitch-deg 5
```

Each run writes a `logs/run-*/` folder with the raw X-Plane / PX4 / ESP32 streams, a run
manifest, an integrity summary, and (optionally) post-processed plots and metrics. See
[`docs/project_spec.md`](docs/project_spec.md) for the X-Plane UDP setup, packet formats,
port checklist, and the full test protocol.

There is also a standalone axis-coupling diagnostic:

```bash
python host/tracking_error_tester.py --stewart-com COM13 --px4-com COM9
```

## Hardware

- **Stewart platform:** 6× RC-airplane-grade servos driven by an ESP32 (50 Hz PWM). No
  pose feedback / encoders (open-loop actuation).
- **Flight controller:** Holybro Pix32 v6 running PX4, communicating over USB MAVLink.
- **Simulator host:** PC running X-Plane 12 + the Python host.

## Reproducing the reported results

All reported figures and metrics were generated at commit
`b5364fa37fcd278634eba88721aa8ea819bfcfbd`. Check that out to reproduce them exactly.

## Documentation

- [`docs/project_spec.md`](docs/project_spec.md) — full system spec, interfaces, UDP packet
  formats, experiment + latency-measurement protocol, acceptance criteria.
- [`docs/coordinates.md`](docs/coordinates.md) — platform geometry and coordinate conventions.
- [`docs/Accuracy.md`](docs/Accuracy.md) — open-loop calibration / validation notes.
- [`ToDo.md`](ToDo.md) — roadmap and task tracking.

## Citation

If this work is useful to you, please cite the associated KSAS Spring Conference
paper *(citation to be added on publication)*.

## License

Released under the [MIT License](LICENSE).
