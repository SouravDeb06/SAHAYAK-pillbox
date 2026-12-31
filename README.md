💊 Sahayak — Visual & Voice Pillbox for Senior Citizens

Sahayak is an accessible, offline-first Progressive Web App (PWA) designed to help senior citizens manage their daily medications safely and independently while keeping family caregivers informed.
🔗 Live Demo: https://sahayak-a-daily-pillbox.vercel.app/

🧩 The Problem

Senior citizens often manage multiple daily prescriptions while facing:
• Small, unreadable text on medicine strips and packaging.
• Language barriers when instructions are written only in English.
• Dosage confusion, leading to missed doses or accidental double-dosing.
• Complex app interfaces cluttered with charts, notifications, and tiny buttons.

💡 The Solution

Sahayak replaces cluttered medical dashboards with a calm, high-contrast, zero-friction interface built around visual recognition and voice assistance:
• 🎨 Visual Pill Matching (PillGraphic): Displays custom SVG graphics matching the real tablet's shape (Round, Capsule, Oval) and color (White, Yellow, Blue, Pink, Red).
• 🗣️ Multilingual Voice Readout (Web Speech API): Reads clear dosage instructions aloud with one tap in English, Hindi (हिन्दी), and Bengali (বাংলা).
• ✅ Double-Dose Prevention: Large, tactile "I Took It" buttons lock and timestamp completed doses for the current day and automatically reset the next morning.
• 👨‍👩‍👧 Dual-Mode Interface:
	• Senior Dashboard: Extra-large typography, high-contrast cards, and Sun / Afternoon / Moon time windows.
	• Caregiver Setup: Easy prescription builder, audio alarm configuration, and a "Load Sample Prescription" button for instant testing.
• 📲 WhatsApp Family Updates & Cloud Sync: Generates one-tap daily status summaries via WhatsApp (wa.me) and supports optional real-time Firebase sync across caregiver and senior devices.
• 📡 Offline-First PWA: Installable on Android, iOS, and desktop with full localStorage fallback when internet connectivity drops.

🛠️ Tech Stack

• Frontend: React, TypeScript, Vite
• Styling & Icons: Tailwind CSS, Lucide React
• Voice & Audio: Browser Web Speech API (SpeechSynthesis), Web Audio API
• Offline & Storage: Progressive Web App (Vite PWA / Service Workers), localStorage
• Cloud Sync (Optional): Firebase Authentication & Cloud Firestore

🚀 Getting Started Locally


1. Clone the repository

bash
git clone https://github.com/your-username/sahayak-pillbox.git
cd sahayak-pillbox
Use code with caution.

2. Install dependencies

bash
npm install
Use code with caution.

3. Configure Environment Variables (Optional)

Sahayak works out-of-the-box in offline/guest mode using localStorage. To enable cross-device Firebase cloud sync, copy .env.example to .env and add your Firebase credentials:
bash
cp .env.example .env
Use code with caution.

4. Run the development server

bash
npm run dev
Use code with caution.

📸 Screenshots

(Tip: Add 2–3 screenshots here showing the Senior Dashboard, Visual Pill Shapes, and Caregiver Setup)

Senior Dashboard (High Contrast)	Caregiver Prescription Setup	

📸 ScreenshotsExport to Sheets

🎯 Future Roadmap

• [ ] OCR camera scan to auto-fill medicines directly from printed prescriptions.
• [ ] Pill refill countdown alerts for caregivers.
• [ ] Native push notifications for background dose reminders.

📄 License

This project is open-source and available under the MIT License.
