# 🔊 Mac Total Volume

Mac Total Volume is a macOS menu bar app that lets you control each app’s volume separately. Turn down your browser without lowering the volume of your music or calls.

---

## ✨ Features

- 🎚️ Adjust the volume of each app separately
- 🔇 Mute and unmute individual apps
- 🫧 Use Liquid Glass sliders on macOS 26 and later
- 🖥️ Access the controls from your Mac’s menu bar

---

## 📋 Requirements

- macOS 14.2 or later
- Xcode 26 or later
- System Audio Recording permission when prompted

---

## 🚀 Installation & Usage

### 1️⃣ Clone the Repository

On GitHub, click **Code → HTTPS** and copy the repository URL. Open Terminal and run these commands with your copied URL:

```bash
git clone YOUR_REPOSITORY_URL MacTotalVolume
cd MacTotalVolume
```

---

### 2️⃣ Open in Codex

Open the cloned `MacTotalVolume` folder in Codex and paste this prompt:

> Open `Mac Total Volume.xcodeproj` in Xcode and help me build and run it on My Mac.

---

### 3️⃣ Build & Run

- In Xcode, select the **Mac Total Volume** scheme and **My Mac** as the run destination.
- Click **▶ Run** or press **⌘R**.

---

### 4️⃣ Adjust App Volume

- Play audio in an app, such as your browser or music player.
- Click the **Mac Total Volume** speaker icon in the menu bar.
- Move the slider next to the app you want to adjust.
- Allow **System Audio Recording** if macOS asks.

---

## ⚙️ How It Works

- Core Audio detects apps that are playing sound.
- Each slider controls the audio level of its own app.

---

## 📌 Notes

- If the panel is empty, start playing audio in an app.
- If the panel closes when you click away, click the menu bar icon to reopen it.

---

## 🛠️ Tech Stack

- Swift
- SwiftUI
- Core Audio

---

## 🌟 Support

If you find Mac Total Volume useful, give the repository a ⭐ on GitHub!
