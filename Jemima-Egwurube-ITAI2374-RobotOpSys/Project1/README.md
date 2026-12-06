# Cooperative PiDog Homing: Two Robot Dogs Find Each Other

ITAI 2376 Deep Learning, Project 1

Two SunFounder PiDog robots, each running on a Raspberry Pi 5, search a room, find each other using sound, camera vision and onboard sensors, and then sit down and howl when they meet.

> Group project. My contributions: debugging the control code, adding the ArUco marker search (as an alternative to pink-color detection), and writing the project documentation.

<!-- TODO: add a demo GIF or link to the demo video, e.g. ![demo](results/demo.gif) -->

---

## 1. Problem

Two small quadruped robots start in the same room with no map and no shared coordinates. Each must locate the other and move next to it, using only cheap onboard sensors.

Why this is hard:

- **Nothing identifies the peer by itself.** The ultrasonic sensor sees any obstacle, the sound sensor hears any noise, and a pink sticky note is just a color blob.
- **Odometry is poor.** The PiDog has a gyro but no magnetometer, so heading drifts. Step length is only roughly known.
- **Two moving robots.** If both walk toward each other blindly they can overshoot or collide.
- **Gait noise.** Servos and walking swamp the sound sensor and ultrasonic readings, so sensing has to happen while standing still.

## 2. Approach

One script (`cooperative_pidog.py`) runs on each dog (`--id A` or `--id B`). The dogs talk over a UDP heartbeat. If the heartbeat from the peer stops, the dog stands still.

The system is layered. Each flag adds a capability on top of the basic behavior.

| Mode / flag | What it does |
|---|---|
| *(default)* | Rotate and scan with the head (three yaw angles, about +/-70 degrees total). On a stable detection of the peer's pink note, sit and howl. |
| `--approach` | **Sound first, then camera.** If the camera sees nothing, send a UDP `CALL`. The peer barks. The sound direction sensor gives a bearing, the dog turns toward it and hops forward. After every hop the camera looks first. Sit and howl only once the target is centered *and* near for 1.5 s. |
| `--nav` | IMU heading from the integrated gyro, closed-loop turns, step odometry, sector-by-sector search coverage, remembered target position, and range-scan detours around obstacles. |
| `--identify` | The seeker asks the peer to flash its light bar yellow and checks the camera for the extra yellow near the pink note. A pink object that does not answer is ignored for 30 s. |
| `--meet` | Implies `--approach --nav --identify`. The dogs share range estimates over UDP, fuse them, and each covers half the gap so they meet in the middle. |
| `--marker` | Detect an ArUco marker (dog A wears ID 0, dog B wears ID 1) instead of pink. The marker ID *is* the identity, and its apparent size gives metric range via a pinhole model. |
| `--anchor` | One dog holds position and only sweeps in place so the other does the exploring. |
| `--confirm-dog` | Optional: also run vilib's COCO object detector and require a "dog" box around the pink note. This is the only learned-model component. |

### Pipeline (per control loop)

1. **Detect**: HSV color mask (or ArUco) on the latest frame, then largest contour. A detection counts only if it is stable across 5 consecutive frames.
2. **Track**: turn to center the target. Use IMU-based closed-loop turns when `--nav` is on.
3. **Range**: estimate distance from pink area (area ~ 1/range^2), ultrasonic reading, or marker size. Accept the ultrasonic value only if it roughly agrees with the visual estimate, so a wall is not mistaken for the peer.
4. **Approach**: step forward in sized hops. Refuse any forward step if something is closer than 15 cm.
5. **Latch**: centered and near for `RECOGNIZE_HOLD_SEC` leads to sit and howl. If pink is unseen for 8 s while sitting, stand up and resume the search.

### Live debugging view

Each dog serves its annotated camera feed at `http://<dog-ip>:8080/`. Clicking the pink note on that page calibrates that camera's hue threshold.

## 3. Results

> **TODO before submitting:** replace the placeholders below with your real measurements and add the files to `results/`. The numbers here are not filled in on purpose so nothing is claimed that was not measured.

### Metrics to report

| Experiment | Modes compared | Trials | Success rate | Median time to meet (s) | Notes |
|---|---|---|---|---|---|
| Camera-only scan | default vs `--approach --no-sound` | _N_ | _%_ | _s_ | |
| Sound + camera | `--approach` | _N_ | _%_ | _s_ | |
| Full cooperative | `--meet` | _N_ | _%_ | _s_ | |
| Marker vs pink | `--marker` vs pink | _N_ | _%_ | _s_ | False positives? |

Suggested definition: *success* = both dogs end in `RECOGNIZED_SITTING` within MAX_STEPS and without a safety refusal or fault.

### Visuals to include in `results/`

- `results/demo.gif` or a demo video link
- `results/camera_view.png`: screenshot of the annotated feed (yellow box, STABLE label)
- `results/sound_test.txt`: output of `--sound-test` showing front/left/right/back labels
- `results/imu_test.txt`: output of `--imu-test` and the gyro scale you settled on
- `results/log_excerpt.txt`: a console log showing `Target estimate`, `Distance to peer`, `Identify ... PEER CONFIRMED`
- A plot of detected range vs. true range if you calibrated `--focal-px`

## 4. How to run

### Hardware

- 2x SunFounder PiDog, each with a Raspberry Pi 5, camera, ultrasonic sensor, and sound direction sensor
- Both Pis on the same network
- Pink sticky note on each dog (or printed ArUco markers for `--marker`)
- A cleared, level area. **Supervise the robots at all times.** There is no guarantee of collision avoidance or rendezvous.

### Setup (on each Pi)

```bash
# 1. SunFounder stack (robot-hat, vilib, pidog): follow SunFounder's PiDog install docs
# 2. Python deps
python3 -m venv --system-site-packages .venv && source .venv/bin/activate
pip install -r requirements.txt
```

`--system-site-packages` lets the venv see the SunFounder packages and the Pi camera libraries installed system-wide.

### First-time calibration (recommended order)

```bash
python cooperative_pidog.py --sound-test                  # clap around the dog; check front/left/right/back
python cooperative_pidog.py --imu-test                    # turn the dog by hand; heading should rise turning left
python cooperative_pidog.py --make-markers                # only if using --marker
```

If left/right are swapped, use `--sound-invert` or `--invert-turn`. If the heading goes the wrong way, use `--imu-sign -1`. If a 90 degree hand turn does not read 90, adjust `--gyro-scale`.

### Run (one command per dog)

Replace the IPs with each peer's address.

```bash
# Dog A
python cooperative_pidog.py --id A --peer 192.168.1.42

# Dog B
python cooperative_pidog.py --id B --peer 192.168.1.41
```

Common variants:

```bash
python cooperative_pidog.py --id A --peer <B_IP> --approach           # sound, then camera
python cooperative_pidog.py --id A --peer <B_IP> --meet               # full cooperative mode
python cooperative_pidog.py --id A --peer <B_IP> --marker --meet      # ArUco instead of pink
python cooperative_pidog.py --id A --peer <B_IP> --meet --anchor      # use --anchor on ONE dog only
python cooperative_pidog.py --id A --peer <B_IP> --dry-run            # print actions, no movement
```

Run `python cooperative_pidog.py --help` for every option. Stop a run with Ctrl+C. One dog sends a `STOP` message to the other when it shuts down.

## 5. Data access notes

There is no static dataset. Data comes live from the robots' sensors. See [`data/README.md`](data/README.md) for what is collected, how to generate markers, and what should not be committed.

## 6. What I learned and next steps

### What I learned

- **Cheap sensors need cross-checks.** None of the sensors can identify the peer alone. Combining sound (coarse direction), camera (precise direction), ultrasonic (safety), and a light-bar handshake is far more reliable than any one of them.
- **A marker ID beats a color.** ArUco gives identity and metric range for free, while pink-by-color can be fooled by anything pink and depends on lighting. This is why the marker mode was worth adding.
- **Dead reckoning drifts.** Gyro-only heading and step-count odometry are only trustworthy for short hops, so the design re-observes the target after every hop instead of trusting old estimates.
- **Sense while still.** Gait noise corrupts the sound and ultrasonic sensors, so the loop is strictly move, stop, sense.
- **Debuggability matters.** The live annotated camera feed, periodic status lines, and `--dry-run`, `--sound-test`, and `--imu-test` made hardware problems much faster to find.
- **Honest scope.** Most of the vision here is classical computer vision (HSV masks, contours, ArUco). The only deep learning component is the optional COCO detector behind `--confirm-dog`, which can miss a toy robot.

### Next steps

- Fill in the results table above with repeated trials and a clear success definition.
- Train or fine-tune a small detector on images of the PiDog itself to replace the pink note and make `--confirm-dog` reliable.
- Replace step-count odometry with visual odometry or wheel-free sensor fusion to reduce drift.
- Build the single-file 2D simulator (`pidog_sim.py`) so search strategies can be compared over many trials before running on hardware.
- Add a single launcher so both dogs can be started from either one.
- Handle more than two dogs, and add moving obstacles.

## Project structure

```
DeepLearning-ITAI2376/
└── Project1/
    ├── README.md
    ├── cooperative_pidog.py     # main controller (run on each dog)
    ├── requirements.txt
    ├── .gitignore
    ├── data/                    # data notes (no static dataset)
    │   └── README.md
    └── results/                 # metrics, screenshots, logs, demo
```

## Safety and limitations

Experimental code. The ultrasonic and sound sensors are hints, not guarantees, and the script cannot promise collision avoidance or a successful meeting. Run in a cleared, level area with a person watching.
