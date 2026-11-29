<div align="center">

# 🎬 PitchCut AI

### Record it. Edit it. Get coached.

**An intelligent presentation video editor and speaking coach for students and job seekers.**

![Platform](https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white)
![Built with Flutter](https://img.shields.io/badge/built%20with-Flutter-02569B?logo=flutter&logoColor=white)
![Firebase](https://img.shields.io/badge/backend-Firebase-FFCA28?logo=firebase&logoColor=black)

</div>

---

## What is PitchCut AI?

Presenting on camera is hard. You pause too long, drift out of frame, shake the phone, and you only notice when you watch yourself back, if you ever do.

**PitchCut AI** is a mobile app that fixes this in one place. You record a short presentation, trim and polish it with built-in editing tools, and let the app **analyse your delivery** and tell you exactly what to improve. It then gives you a **performance score** so you can see yourself getting better with every take.

It is made for:

- 🎓 **Students** practising class presentations, pitches and viva talks
- 💼 **Job seekers** recording video introductions and interview practice
- 🎤 **Anyone** who wants to look and sound more confident on camera

---

## How it works

```
   Record or import  ──►  Edit  ──►  Analyse  ──►  Add captions  ──►  Export
         🎥                ✂️          📊              💬               📤
                                         │
                                         ▼
                              Score + tips + history
```

1. **Record or import.** Film yourself with the in-app camera, or pick a video from your gallery.
2. **Edit.** Trim the start and end, cut out mistakes, merge clips, crop and rotate.
3. **Analyse.** Tap *Analyse* and PitchCut AI reviews your pauses, framing, steadiness and pace.
4. **Improve.** Apply one-tap suggestions such as *"Cut this 4-second pause?"* and read your personal tips.
5. **Caption.** Add, edit and time captions, and burn them into your video.
6. **Export and track.** Save the final video and watch your score improve over time.

---

## Features

### 🎥 Record and import
- In-app camera with **front and back** switching and a **countdown timer**
- **Face framing guide** that shows where to place yourself
- Import existing videos from your gallery
- Motion sensors run quietly while you record, to measure how steady the camera was

### ✂️ Video editing
- **Trim, split, merge, crop and rotate**
- Timeline with clip thumbnails and a playhead
- Live preview with play, pause and seek
- **Undo and redo**
- Export with a progress bar and a cancel option

### 🤖 Smart analysis: your speaking coach
| Check | What it tells you |
|---|---|
| **Long pauses** | Finds silences of about 1.5 seconds or more and suggests cutting them |
| **Face position** | Is your face centred and large enough in the frame? |
| **Camera stability** | How shaky was the camera during your take? |
| **Speaking pace** | Are you rushing or speaking too slowly? |

Everything is combined into one **presentation score from 0 to 100**, with a breakdown and up to three plain-English tips.

### 💬 Captions
- Add, edit, delete and re-time captions
- Preview them on your video
- Burn them into the exported file so they show anywhere you share it

### 📈 Projects and progress
- Every recording is saved as a **project**
- **History** with a score-over-time chart, so you can see real improvement
- Open any past report to review its tips

### 🔐 Accounts
- Sign up and log in securely with **Firebase Authentication**
- Your projects and reports belong to your account only

### 🎨 Designed for creators
- Modern **dark "Studio" interface** that keeps the focus on your video
- Clear layouts, large buttons and consistent styling across every screen

---

## Your privacy

- Face detection and motion analysis run **on your phone**.
- Your projects, captions and reports are stored in your own account and are not visible to other users.
- Camera, microphone and storage access are requested only when a feature needs them, and the app explains what happens if you say no.

---

## Built with

| | |
|---|---|
| **App** | Flutter and Dart |
| **State and navigation** | Riverpod, go_router |
| **Backend** | Firebase Authentication, Cloud Firestore |
| **Video engine** | Android Media3 (Kotlin) |
| **Vision** | Google ML Kit face detection |
| **Device features** | Camera, microphone, accelerometer and gyroscope |

---

## Try it

**Requirements:** an Android phone or emulator, and [Flutter](https://docs.flutter.dev/get-started/install) installed.

```bash
git clone https://github.com/salitha07/pitchcut_Ai.git
cd pitchcut_Ai
flutter pub get
flutter run
```

Or download the latest **APK** from the [Releases](https://github.com/salitha07/pitchcut_Ai/releases) page and install it on your phone.

---

## Roadmap

- 🍎 **iOS version** (the editing engine needs an iOS counterpart)
- 🔑 Google, Facebook and Apple sign-in
- 🖼️ Background removal and replacement with natural, real-looking backgrounds
- 🎙️ Live coaching while recording
- 🗣️ Filler-word counter ("um", "like") and pace graph
- ✨ Smart auto-edit: remove every long pause in one tap
- 🤝 AI-written coaching summaries and interview practice mode

---

## License

This project was created as university coursework. Add a licence here if you decide to publish it.

---

<div align="center">

**PitchCut AI**: practise smarter, present with confidence. 🎬

</div>
