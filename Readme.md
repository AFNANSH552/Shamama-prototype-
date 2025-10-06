# Real-time Intent Detection - Lip Sync Tracking

This project is a **web-based real-time intent detection system** that uses **MediaPipe Face Mesh** and browser APIs to track lip movement, detect speech activity, and determine user intent such as **User_Done** and  **User_About_To_Speak** . It integrates video processing and audio analysis to provide responsive signals and visualization for conversational systems.

---

## Features

* **Real-time Face Mesh Tracking** using MediaPipe.
* **Lip Movement Analysis** to detect lips opening, closing, and movement dynamics.
* **Audio Signal Analysis** with Web Audio API for voice activity detection.
* **User Intent Detection** with two primary states:
  * `User_Done` → when the user has finished speaking.
  * `User_About_To_Speak` → when the user is about to speak or continuing.
* **Interactive Dashboard** showing video feed, face mesh overlay, metrics, intent signals, and system logs.
* **Cross-browser Support** (optimized for Chrome/Edge).

---

## 🛠️ Technologies Used

* **HTML5, CSS3, JavaScript (Vanilla JS)**
* **MediaPipe Face Mesh** (for facial landmark detection)
* **WebRTC (getUserMedia API)** for camera and microphone input
* **Web Audio API** for audio analysis
* **Canvas API** for visualization

---

## Project Structure

```
project/
│── index.html       # Main application file with HTML, CSS, and JS
```

---

## How It Works

1. **Face Mesh Initialization** : Uses MediaPipe to detect face landmarks in real-time.
2. **Lip Tracking** : Calculates vertical lip distance and movement thresholds.
3. **Audio Analysis** : Monitors microphone input to detect voice activity.
4. **Intent Logic** :

* If lips closed + silence > threshold → `User_Done = TRUE`.
* If lips open/moving OR audio active → `User_About_To_Speak = TRUE`.

1. **UI Dashboard** : Displays detection results, metrics, and logs in real-time.

---

## How to Run

1. Clone or download this repository.
2. Open the `index.html` file in **Google Chrome** or **Microsoft Edge** (required for MediaPipe + WebRTC).
3. Allow access to your **camera and microphone** when prompted.
4. Click **Start Detection** to begin tracking.

---

## Screenshots (Optional)

* Video feed with lip tracking
* Face mesh overlay
* Output signals (`User_Done`, `User_About_To_Speak`)
* Real-time logs

---

## Requirements & Notes

* Works best in **Chrome** or **Edge** browsers.
* Requires  **camera and microphone permissions** .
* Optimized for **desktop/laptop browsers** (not fully mobile tested).

---

## Future Improvements

* Integration with **speech recognition** for better context understanding.
* Extend intent categories (e.g., emotions, engagement).
* Deploy as a standalone **web app** with backend support.

---

## Author

Developed by Syeda Shamama Afeef .

Feel free to modify, extend, and integrate into conversational A.I. or HCI projects.
