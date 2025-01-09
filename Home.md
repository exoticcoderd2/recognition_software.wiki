How to install everything you need for running the code
---

### Step 1: Install Python on Windows 11

1. **Go to microsoft store and install python 3.10**
   
2. **Install Python:**
   - Once the download is finished, open the installer.
   - **Important:** At the start of the installer, check the box that says **"Add Python to PATH"**.
   - Click **Install Now** and wait for the installation to finish.

3. **Check if Python was installed correctly:**
   - Press `Windows + R` to open the Run box.
   - Type `cmd` and press Enter to open **Command Prompt**.
   - In Command Prompt, type:
     ```bash
     python --version
     ```
     - If Python is installed correctly, you should see something like `Python 3.10.x`.

---

### Step 2: Install Visual Studio (for C++ tools)

1. **Download Visual Studio:**
   - Go to [[Visual Studio Downloads](https://visualstudio.microsoft.com/downloads/)](https://visualstudio.microsoft.com/downloads/).
   - Download **Visual Studio Community** (it’s free).

2. **Install Visual Studio:**
   - Open the installer and choose **"Desktop development with C++"** when asked what to install.
   - Click **Install** and wait for the installation to finish.

---

### Step 3: Set Up Your Project Folder and Virtual Environment

1. **Create a folder for your project:**
   - Open **File Explorer**.
   - Create a folder in **C:** called `YOLO-Project` (or any name you like).

2. **Open Command Prompt:**
   - Press `Windows + R`, type `cmd`, and hit Enter.

3. **Go to your project folder:**
   - In Command Prompt, type:
     ```bash
     cd C:\YOLO-Project
     ```
     This will take you to the folder where you’ll keep your project files.

4. **Create a virtual environment:**
   - In Command Prompt, type:
     ```bash
     python -m venv venv
     ```
     This will create a folder called `venv` inside your project folder.

5. **Activate the virtual environment:**
   - Type this in Command Prompt to turn on the virtual environment:
     ```bash
     venv\Scripts\activate
     ```
     You should see `(venv)` appear at the start of the line in Command Prompt.

---

### Step 4: Install Python Libraries (YOLO and OpenCV)

1. **Upgrade pip (Python's package manager):**
   - In Command Prompt, type:
     ```bash
     python -m pip install --upgrade pip
     ```

2. **Install the necessary libraries:**
   - Install `opencv-python` (for webcam) and `ultralytics` (for YOLO) by typing:
     ```bash
     pip install opencv-python ultralytics
     ```

---

### Step 5: Write and Run the YOLO Code

Now, we’ll write the code that will run YOLOv8 and detect objects using your webcam.

1. **Create a Python file:**
   - In your project folder (`C:\YOLO-Project`), create a file named `detect_objects.py`.

2. **Copy the code into your file:**
   - Open the `detect_objects.py` file with any text editor (like Notepad).
   - Paste the following code into the file:

   ```python
   import cv2
   from ultralytics import YOLO

   # Load YOLOv8 model (you can try other versions like yolov8s.pt)
   model = YOLO("yolov8n.pt")  # Use yolov8n.pt for a smaller model

   # Open the webcam (0 is for built-in webcam, 1, 2, etc., for external ones)
   cap = cv2.VideoCapture(0)

   # Check if the webcam is opened correctly
   if not cap.isOpened():
       print("Error: Could not open webcam.")
       exit()

   # Create a window and resize it to full screen
   cv2.namedWindow('YOLOv8 Object Detection', cv2.WINDOW_NORMAL)
   cv2.resizeWindow('YOLOv8 Object Detection', 1920, 1080)

   while True:
       # Capture a frame from the webcam
       ret, frame = cap.read()
       if not ret:
           print("Error: Failed to capture image.")
           break

       # Use YOLO to detect objects
       results = model(frame)

       # Draw bounding boxes on the frame (updated for YOLOv8)
       frame_with_boxes = results[0].plot()

       # Resize the frame to fit the window (Full HD)
       frame_resized = cv2.resize(frame_with_boxes, (1920, 1080))

       # Display the result
       cv2.imshow('YOLOv8 Object Detection', frame_resized)

       # Stop when the user presses 'q'
       if cv2.waitKey(1) & 0xFF == ord('q'):
           break

   # Release the webcam and close any OpenCV windows
   cap.release()
   cv2.destroyAllWindows()
   ```

3. **Run the code:**
   - In Command Prompt, type:
     ```bash
     python detect_objects.py
     ```
   - The webcam feed should open, and you’ll see a window with boxes around detected objects (like people or animals) in real-time.

---

### Step 6: Testing and Troubleshooting

1. **Stop the webcam feed:**
   - If you want to stop the program, just press the `q` key on your keyboard.

2. **What if the webcam doesn't work?**
   - If your webcam doesn't open, make sure it's connected and not being used by other programs (like Zoom or Skype).
   - Try changing the camera index in this line:
     ```python
     cap = cv2.VideoCapture(0)  # Try using 0, 1, or 2 for different cameras
     ```

3. **Missing libraries or errors:**
   - If the program gives an error about missing libraries, you can install them using pip. For example:
     ```bash
     pip install opencv-python
     pip install ultralytics
     ```

---

### Summary

1. You installed Python and Visual Studio, which are needed for running the code.
2. You set up a virtual environment to keep things organized.
3. You installed libraries like `opencv-python` (for webcam) and `ultralytics` (for YOLOv8).
4. You wrote and ran Python code that uses YOLO to detect objects in your webcam feed.

Now you can experiment with different versions of YOLO and detect various objects in real time!