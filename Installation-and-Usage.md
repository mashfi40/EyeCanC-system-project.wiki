## Requirements
Python 3.11, a webcam and speakers. Run the app on the computer that has the camera.

## Installation
```bash
git clone https://github.com/mashfi40/EyeCanC-system-project.git
cd EyeCanC-system-project
python -m venv venv
venv\Scripts\activate        # macOS/Linux: source venv/bin/activate
pip install django==4.2.7 tensorflow==2.15.* opencv-python numpy pygame
```

## Set local paths
In `eyecanc/eyecanc_app/views.py`, change the model path, the alarm sound paths and the IP camera URL.

## Run
```bash
cd eyecanc
python manage.py migrate
python manage.py runserver
```

## Usage
1. Open http://127.0.0.1:8000/ and sign up.
2. Sign in and choose a detection mode or a video call.
3. In an OpenCV pop-up window, press `q` to quit.
