# Face Detection using Haar Cascades with OpenCV and Matplotlib
## Name : Mithik jain G
## Reg no : 212224240087

## Aim

To write a Python program using OpenCV to perform the following image manipulations:  
i) Extract ROI from an image.  
ii) Perform face detection using Haar Cascades in static images.  
iii) Perform eye detection in images.  
iv) Perform face detection with label in real-time video from webcam.

## Software Required

- Anaconda - Python 3.7 or above  
- OpenCV library (`opencv-python`)  
- Matplotlib library (`matplotlib`)  
- Jupyter Notebook or any Python IDE (e.g., VS Code, PyCharm)

## Algorithm

### I) Load and Display Images

- Step 1: Import necessary packages: `numpy`, `cv2`, `matplotlib.pyplot`  
- Step 2: Load grayscale images using `cv2.imread()` with flag `0`  
- Step 3: Display images using `plt.imshow()` with `cmap='gray'`

### II) Load Haar Cascade Classifiers

- Step 1: Load face and eye cascade XML files 
### III) Perform Face Detection in Images

- Step 1: Define a function `detect_face()` that copies the input image  
- Step 2: Use `face_cascade.detectMultiScale()` to detect faces  
- Step 3: Draw white rectangles around detected faces with thickness 10  
- Step 4: Return the processed image with rectangles  

### IV) Perform Eye Detection in Images

- Step 1: Define a function `detect_eyes()` that copies the input image  
- Step 2: Use `eye_cascade.detectMultiScale()` to detect eyes  
- Step 3: Draw white rectangles around detected eyes with thickness 10  
- Step 4: Return the processed image with rectangles  

### V) Display Detection Results on Images

- Step 1: Call `detect_face()` or `detect_eyes()` on loaded images  
- Step 2: Use `plt.imshow()` with `cmap='gray'` to display images with detected regions highlighted  

### VI) Perform Face Detection on Real-Time Webcam Video

- Step 1: Capture video from webcam using `cv2.VideoCapture(0)`  
- Step 2: Loop to continuously read frames from webcam  
- Step 3: Apply `detect_face()` function on each frame  
- Step 4: Display the video frame with rectangles around detected faces  
- Step 5: Exit loop and close windows when ESC key (key code 27) is pressed  
- Step 6: Release video capture and destroy all OpenCV windows

  ### Load and Display Images

```

import cv2

import matplotlib.pyplot as plt

img = cv2.imread('face4.jpg')

img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

roi = img[100:300, 100:300]

plt.figure(figsize=(10,5))

plt.subplot(1,2,1)

plt.imshow(img)

plt.title("Original Image")

plt.axis('off')

plt.subplot(1,2,2)

plt.imshow(roi)

plt.title("Extracted ROI")

plt.axis('off')

plt.show()

```

<img width="767" height="387" alt="image" src="https://github.com/user-attachments/assets/9ead1205-7ea1-4402-9b75-c6c6aab8da91" />


### Perform Face Detection in Images

```

import cv2

import matplotlib.pyplot as plt

img = cv2.imread('face4.jpg')

gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

faces = face_cascade.detectMultiScale( gray, scaleFactor=1.1, minNeighbors=5 )

for (x, y, w, h) in faces: cv2.rectangle(img, (x,y), (x+w,y+h), (0,255,0), 2)

img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

plt.imshow(img)

plt.title("Face Detection")

plt.axis('off')

plt.show()

```
<img width="515" height="321" alt="image" src="https://github.com/user-attachments/assets/578793f9-cdb2-42a2-bf40-1f4e88a958fb" />


### Perform Eye Detection in Images

```
import cv2

import matplotlib.pyplot as plt

img = cv2.imread('face4.jpg')

gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)



eye_cascade = cv2.CascadeClassifier( cv2.data.haarcascades + 'haarcascade_eye.xml' )

faces = face_cascade.detectMultiScale( gray, scaleFactor=1.1, minNeighbors=6, minSize=(80, 80) )

for (x, y, w, h) in faces:

   face_gray = gray[y:y+h, x:x+w]
   face_color = img[y:y+h, x:x+w]

   upper_face = face_gray[0:int(h*0.6), :]

   eyes = eye_cascade.detectMultiScale(
    upper_face,
    scaleFactor=1.1,
    minNeighbors=8,
    minSize=(20, 15)
)

for (ex, ey, ew, eh) in eyes:
    cv2.rectangle(
        img,
        (x+ex, y+ey),
        (x+ex+ew, y+ey+eh),
        (0, 255, 0),
        2
    )
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

plt.figure(figsize=(8, 8)) 
plt.imshow(img)
plt.title("Eye Detection") 
plt.axis('off')
plt.show()

```
<img width="640" height="391" alt="image" src="https://github.com/user-attachments/assets/63929713-3f6a-49bb-9c2e-e568c0f2d075" />


### Perform Face Detection on Real-Time Webcam Video

```

import cv2
import matplotlib.pyplot as plt
import time
import os
import urllib.request

# Download Haar Cascade XML
url = "https://raw.githubusercontent.com/opencv/opencv/4.x/data/haarcascades/haarcascade_frontalface_default.xml"

xml_path = os.path.abspath("haarcascade_frontalface_default.xml")

if not os.path.exists(xml_path):
    urllib.request.urlretrieve(url, xml_path)

# Load face detector
face_cascade = cv2.CascadeClassifier(xml_path)

if face_cascade.empty():
    raise Exception("Face detector not loaded!")

# Open webcam
cap = cv2.VideoCapture(0)

if not cap.isOpened():
    raise Exception("Camera not detected")

plt.ion()
fig, ax = plt.subplots(figsize=(10, 6))

start_time = time.time()

try:
    while True:

        # Run for 30 seconds
        if time.time() - start_time >= 30:
            print("30 seconds completed")
            break

        ret, frame = cap.read()

        if not ret:
            print("Camera not detected")
            break

        # Convert to grayscale
        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

        # Detect faces
        faces = face_cascade.detectMultiScale(
            gray,
            scaleFactor=1.1,
            minNeighbors=5,
            minSize=(30, 30)
        )

        # Draw green rectangles and labels
        for (x, y, w, h) in faces:

            cv2.rectangle(
                frame,
                (x, y),
                (x + w, y + h),
                (0, 255, 0),
                2
            )

            cv2.putText(
                frame,
                "Face Detected",
                (x, y - 10),
                cv2.FONT_HERSHEY_SIMPLEX,
                0.7,
                (0, 255, 0),
                2
            )

        # Convert BGR to RGB
        frame = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)

        # Display output
        ax.clear()
        ax.imshow(frame)
        ax.set_title("Real-Time Face Detection")
        ax.axis("off")

        fig.canvas.draw_idle()
        plt.pause(0.01)

except KeyboardInterrupt:
    print("Webcam stopped")

finally:
    cap.release()
    plt.close(fig)
    plt.ioff()

```
<img width="636" height="504" alt="image" src="https://github.com/user-attachments/assets/b879132f-d445-4dc7-8514-680eff76ce8d" />


### RESULT :
Thus, Face Detection using Haar Cascades with OpenCV and Matplotlib is verified.
