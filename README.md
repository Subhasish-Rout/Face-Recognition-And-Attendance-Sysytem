# Face Recognition Attendance System

## 📌 Project Overview

The **Face Recognition Attendance System** is a Python-based project that uses computer vision and deep learning techniques to detect and recognize human faces.

The system captures faces through a camera, identifies registered individuals using a trained model, and supports attendance data management using SQLite and CSV files.

The main goal of this project is to make attendance management easier and reduce manual effort.

## 🚀 Features

- Face detection using OpenCV Haar Cascade Classifier.
- Face recognition using a trained deep learning model.
- Image preprocessing using OpenCV.
- Real-time face detection through an IP Webcam.
- SQLite database for attendance data storage.
- Export attendance records to CSV format.
- Automatic face image preprocessing and label generation.

## 🛠️ Technologies Used

- **Python** – Main programming language.
- **OpenCV** – Face detection and image processing.
- **NumPy** – Numerical operations.
- **Keras / TensorFlow** – Deep learning model.
- **Pickle** – Saving processed image data and labels.
- **SQLite** – Attendance database management.
- **CSV** – Exporting attendance records.

## 📂 Project Structure

```text
Face-Recognition-And-Attendance-System/
│
├── consolidated.py
├── deploy.py
├── excel.py
├── finalmodel.h5
├── haarcascade_frontalface_default.xml
├── attendance.db
├── attendance.csv
│
├── images/
│   └── Face training images
│
├── clean_data/
│   ├── images.p
│   └── labels.p
│
└── README.md
```

## ⚙️ Installation

**1. Clone the repository**

```bash
git clone https://github.com/Subhasish-Rout/Face-Recognition-And-Attendance-Sysytem.git
```

**2. Navigate to the project directory**

```bash
cd Face-Recognition-And-Attendance-Sysytem
```

**3. Install the required libraries**

```bash
pip install opencv-python numpy tensorflow keras
```

## ▶️ How to Run

**Step 1: Prepare the Dataset**

Place the face images inside the `images` folder.

**Step 2: Preprocess the Images**

Run the preprocessing script:

```bash
python consolidated.py
```

This script resizes images, converts them into grayscale, and saves the processed images and labels using Pickle.

**Step 3: Configure the Model**

Place the trained model (`finalmodel.h5`) and Haar Cascade XML file in the project directory.

Update their file paths in `deploy.py` according to your system.

**Step 4: Configure IP Webcam**

Connect your phone and computer to the same Wi-Fi network.

Update the IP Webcam URL in `deploy.py`:

```python
URL = 'http://YOUR_IP_ADDRESS:8080/shot.jpg'
```

**Step 5: Run Face Recognition**

```bash
python deploy.py
```

The system detects faces from the camera stream and displays the predicted identity.

Press `q` to close the camera window.

## 📊 Attendance Management

The project uses an SQLite database (`attendance.db`) to store attendance records.

The `excel.py` script exports attendance records into a CSV file (`attendance.csv`) containing:

- ID
- Name
- Date
- Time

Run the export script using:

```bash
python excel.py
```

## 🔮 Future Improvements

- Support multiple registered users.
- Improve face recognition accuracy.
- Integrate automatic attendance marking with face recognition.
- Develop a user-friendly graphical interface.
- Add attendance reports and analytics.

## 👨‍💻 Author

**Subhasish Rout**

GitHub: https://github.com/Subhasish-Rout

---

⭐ If you find this project useful, consider giving it a star!
