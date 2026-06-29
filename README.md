# Biometric Face Detection & Recognition AI

An advanced full-stack artificial intelligence application designed for automated face detection, segmentation, and biometric recognition in both static photographs and real-time live camera streams. 

This suite leverages the state-of-the-art vision models to extract exact geometric coordinates, estimate demographics, track emotional expressions, detect wearable accessories, and perform accurate match-recognition against a local identity database.

---

## 🚀 Core Features

- **Automated Biometric Scanning**: Upload any portrait or group photograph. The system instantly isolates facial boundaries, calculates percentage bounding box coordinates, and matches facial signatures against registered database profiles.
- **Live Camera HUD Terminal**: Activate a responsive, real-time webcam frame with high-fidelity tracking bracket overlays. Includes optional synthesizers for audio status chimes.
- **Continuous Auto-Scan Protocol**: Turn on automated scanning at adjustable frequencies (e.g., every 3s, 5s, 10s) to continuously monitor, register, and report individuals entering the camera frame.
- **Biometric Profile Register**: Create and manage an identity database. Each portrait profile is analyzed to generate a distinct, durable physical signature detailing gender, hair, facial hair, age, and unique traits.
- **Detailed Demographic Diagnostics**: Detects and compiles secondary features, including:
  - **Gender & Age Range**
  - **Primary Expression & Secondary Emotions** (e.g. Smiling, Neutral, Focussed, Surprised)
  - **Accessories Detected** (e.g. Glasses, Hats, Piercings)
  - **Structural Facial Traits**
- **Persistent Scan Registry Log**: Every single diagnostic run is saved to a persistent client-side log, allowing comprehensive retrospective review of historical biometric reports.
- **Quick Demo Mode**: Comes pre-populated with default database profiles and diverse test assets for instant validation without needing immediate webcam configuration.

---

## 🛠️ Technology Stack

### Backend Services
- **Runtime Environment**: Node.js & Express Server (TypeScript-native)
- **AI Core**: Advanced deep learning vision endpoints
- **API Proxy Architecture**: Secure server-side routes to protect key signatures and safely process heavy base64 image streams.

### Frontend Client
- **Framework**: React 19 & TypeScript
- **Styling**: Tailwind CSS v4 with custom dark mode theme pairing (off-blacks, space slate, and glowing cyber-cyan accents)
- **HUD Animations & Vector Assets**: Lucide React iconography and custom canvas/CSS scanning sweeps
- **Bundler & Dev Server**: Vite with fully integrated middleware configurations

---

## 📦 Installation & Setup

1. **Install Dependencies**:
   ```bash
   npm install
   ```

2. **Configure Environment Variables**:
   Create a `.env` file in the root directory:
   ```env
   GEMINI_API_KEY="YOUR_SECURE_API_KEY"
   APP_URL="YOUR_HOSTED_APP_URL"
   ```

3. **Start the Development Server**:
   ```bash
   npm run dev
   ```

4. **Build for Production**:
   ```bash
   npm run build
   ```

5. **Start Production Server**:
   ```bash
   npm run start
   ```

---

## 🎨 Design Theme & Aesthetics

- **Font Pairing**: Styled with modern, tech-forward sans-serif typography (`Inter` & `Space Grotesk`) paired with a command-line developer mono font (`JetBrains Mono`).
- **Cyberpunk Tactical HUD Layout**: Designed using deep navy backdrops (`#070a13` and `#0b0f19`) contrasted against bright fluorescent cyans, alerts, and glowing indicator lights to represent real security monitoring systems.
- **Audio Synthesis**: Utilizes the browser's native `AudioContext` to construct real-time synthetic beeps, hums, and sonar chimes on successful locks or unregistered intruder warnings.
