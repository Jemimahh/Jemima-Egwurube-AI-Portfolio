# Data access notes

This project does **not** use a fixed dataset. Its "data" is generated live by each robot's sensors while it runs:

| Source | What it provides | Used for |
|---|---|---|
| Pi camera (via `vilib`) | 640x480 frames | Pink sticky-note detection or ArUco marker detection |
| Ultrasonic sensor | Distance in cm | Range gating and the 15 cm forward-step safety refusal |
| Sound direction sensor (`dog.ears`) | Bearing 0-359 degrees | Coarse "which way is the peer" hint |
| IMU gyro (`dog.gyroData`) | Raw yaw rate | Heading for `--nav` closed-loop turns |
| UDP heartbeat (port 50555) | Peer state, range estimate | Coordination between the two dogs |

## Things you can generate yourself

- **ArUco markers** (for `--marker` mode): `python cooperative_pidog.py --make-markers` writes `marker_0.png` (dog A) and `marker_1.png` (dog B). Print them and attach one to each dog.
- **Pink note calibration**: open `http://<dog-ip>:8080/` and click the center of the pink sticky note. The hue is stored in memory for that run.
- **Logs and recordings**: save console output and screen recordings of the camera feed into `../results/`.

## Not committed

Raw video, personal photos, and anything with network details (IP addresses) should stay out of the repo. `.gitignore` already skips `marker_*.png` and `results/*.mp4`.
