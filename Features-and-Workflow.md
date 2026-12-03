## Features
- Register and log in with email and password
- Webcam detection
- External (IP) camera detection
- Video upload detection
- Create or join video meetings

## Detection steps
1. Capture frames.
2. Find the face and eyes with OpenCV Haar cascades.
3. Classify each eye with the model.
4. Raise the score for closed eyes and lower it for open eyes.
5. In live camera modes, play an alarm when the score goes above 15.

## Diagrams
### System overview
![System overview](https://raw.githubusercontent.com/mashfi40/EyeCanC-system-project/main/Cam%20Based%20Scenario.png)

### Detection flow
![Detection flow](https://raw.githubusercontent.com/mashfi40/EyeCanC-system-project/main/Cam%20Based%20Scenario%20%282%29.png)

### User workflow
![User workflow](https://raw.githubusercontent.com/mashfi40/EyeCanC-system-project/main/work.png)

### Use cases
![Use cases](https://raw.githubusercontent.com/mashfi40/EyeCanC-system-project/main/use%20case.png)

## Known limitations
- The video upload mode's alarm does not trigger because the score resets on every frame.
- File paths and the IP camera address are hardcoded.
- This is an academic prototype and should not be relied on for safety.
