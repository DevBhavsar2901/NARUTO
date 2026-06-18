# 🌀 NARUTO - Hand Gesture Anime Effects Using MediaPipe

An interactive web application that uses **MediaPipe Hand Tracking**, **HTML5 Video**, **JavaScript**, and **Computer Vision** to trigger Naruto-themed visual effects and sounds in real time using hand gestures.

## 🎥 Project Demo

Control powerful anime abilities using your hands:

- ✋ Left Hand → Rasengan (Naruto)
- ✋ Right Hand → Chidori (Sasuke)
- 🔊 Real-time Sound Effects
- 🎆 Animated Video Effects
- 📷 Live Webcam Tracking
- 🤖 AI-Powered Hand Detection using MediaPipe

---

## 🚀 Features

### Hand Tracking
- Detects up to two hands simultaneously.
- Tracks 21 hand landmarks per hand.
- Real-time hand position monitoring.

### Gesture Recognition
- Identifies open-palm gestures.
- Determines left and right hands separately.
- Activates effects only when the hand is opened.

### Naruto Effects
- Naruto Rasengan effect for left hand.
- Sasuke Chidori effect for right hand.
- Dynamic effect positioning based on hand movement.
- Smooth visual transitions and opacity effects.

### Audio Effects
- Rasengan sound effect.
- Chidori sound effect.
- Automatic audio start and stop based on gestures.

### Visual Enhancements
- Dark cinematic overlay.
- Screen blend effects.
- Real-time landmark visualization.
- Animated effect videos.

---

## 🛠️ Technologies Used

### Frontend
- HTML5
- CSS3
- JavaScript (ES6)

### Computer Vision
- MediaPipe Hands
- MediaPipe Drawing Utils
- MediaPipe Camera Utils

### Multimedia
- HTML5 Video
- HTML5 Audio
- Canvas API

---

## 📂 Project Structure

```text
NARUTO/
│
├── index.html
│
├── assets/
│   ├── naruto.mp4
│   ├── sasuke.mp4
│   ├── rasengan.mp3
│   └── chidori.mp3
│
└── README.md
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/DevBhavsar2901/NARUTO.git
```

### Navigate to Project

```bash
cd NARUTO
```

### Run Project

Open:

```text
index.html
```

or launch using VS Code Live Server.

---

## 🧠 How It Works

### Step 1: Webcam Access

The application accesses the user's webcam through MediaPipe Camera API.

### Step 2: Hand Detection

MediaPipe Hands detects:

- Hand landmarks
- Finger positions
- Hand orientation
- Left/Right hand classification

### Step 3: Gesture Analysis

The system checks whether:

```javascript
Finger Tip Distance > Finger Joint Distance
```

If at least 3 fingers are extended:

```javascript
Open Hand = TRUE
```

### Step 4: Effect Activation

#### Left Hand

Triggers:

- Rasengan Animation
- Rasengan Audio

#### Right Hand

Triggers:

- Chidori Animation
- Chidori Audio

### Step 5: Dynamic Positioning

Effects follow the hand in real time using landmark coordinates.

---

## 🎯 Hand Controls

| Gesture | Hand | Effect |
|----------|------|---------|
| Open Palm | Left | Rasengan |
| Open Palm | Right | Chidori |
| Close Hand | Left | Stop Rasengan |
| Close Hand | Right | Stop Chidori |

---

## 📸 Output

### Naruto Mode
- Blue energy sphere
- Rasengan sound
- Hand-following animation

### Sasuke Mode
- Lightning effect
- Chidori sound
- Dynamic visual tracking

---

## 🔥 Future Improvements

- Shadow Clone Jutsu
- Sharingan Detection
- Fire Style Effects
- Hand Sign Recognition
- Full Naruto Character Overlay
- AR-Based Anime Filters
- Mobile Device Support

---

## 📈 Learning Outcomes

This project demonstrates:

- Computer Vision
- Gesture Recognition
- Real-Time Tracking
- Multimedia Processing
- Frontend Development
- Human-Computer Interaction
- MediaPipe Integration

---

## 👨‍💻 Author

**Dev Bhavsar**

GitHub:
https://github.com/DevBhavsar2901

---

## ⭐ Support

If you like this project:

⭐ Star the repository

🍴 Fork the repository

🛠️ Contribute to future improvements

---

## 📜 License

This project is created for educational and learning purposes.
