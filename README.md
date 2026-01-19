# Third Umpire System (Python, Tkinter, OpenCV, Pillow)
![image alt](https://github.com/shari123455/third-umpire-system/blob/ca6ff88c722eebd5a40db93d6c4ea98cc7f78932/umpire%20system.jpg)
## Description
A Python-based “Third Umpire System” simulating cricket match video review decisions. This desktop application demonstrates GUI design, video processing, and multithreading, allowing interactive “Out” or “Not Out” decisions with visual effects.

## Features
- **Video Playback Control**: Play, pause, forward, and rewind video clips at different speeds
- **Decision Simulation**: Display "Pending", "Sponsor", and "Out/Not Out" images to simulate third umpire decisions
- **GUI Interface**: Interactive buttons for controlling playback and making decisions
- **Multithreading**: Ensures smooth video and UI updates without blocking
- **Image Processing**: Uses Pillow and OpenCV to display and manipulate images in Tkinter

## Built With
- Python 3
- Tkinter (GUI development)
- OpenCV (cv2) for video and image processing
- Pillow (PIL) for image handling in GUI
- imutils for image/video resizing
- threading and functools for smooth interactive functionality


## How to Run
1. Install Python 3.x
2. Install required libraries:  
   ```bash
   pip install opencv-python pillow imutils

