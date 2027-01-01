# 👑 Verdant — Royal Life OS

> A sleek, single-file personal productivity & finance dashboard combining **Daily Habits**, **Daily Tasks**, and **Monthly Finance (MAD)** — with interactive analytics, PDF period reports, JSON backups, and optional real-time **Firebase Cloud Sync**.

![Single File](https://img.shields.io/badge/Architecture-Single%20HTML%20File-0B3D2E?style=flat-square)
![Currency](https://img.shields.io/badge/Currency-MAD-C9A227?style=flat-square)
![Zero Build](https://img.shields.io/badge/Build%20Step-None%20Required-16694E?style=flat-square)
![Sync](https://img.shields.io/badge/Cloud%20Sync-Firebase%20RTDB%20%2F%20Firestore-1F8A65?style=flat-square)

---

## ✨ Features

### 1. Executive Dashboard
- **4 Real-Time KPI Cards**: Track **Today's Habits (%)**, **Tasks Completed** (including carry-over tasks finished today), **Budget Remaining (MAD)**, and **Net Monthly Balance & Savings Rate**.
- **Today's Momentum Meter**: Live sidebar progress bar calculated strictly from **today's habits** and **today's tasks** (plus any carry-over tasks completed today).
- **Interactive Habit Consistency Chart**:
  - Switch between **Week (7 Days)**, **14 Days**, and **Full Month**.
  - Filter across **All Habits** or isolate any individual habit.
  - Toggle between smooth **Line** and color-coded **Bar** charts.
  - Navigate **Previous / Next / Today** across any time range.
- **Monthly Spending Doughnut Chart**: Visual breakdown of expenses colored to match your budget categories.
- **Quick-Action Panels**: Check off or edit today's habits directly from the Dashboard, and browse/check off/edit tasks with a built-in day switcher.
- **Export Period PDF**: Generate a styled Royal Green & Gold PDF report for **This Week**, **This Month**, **Last 30 Days**, or any custom **Start / End Date**. Choose which sections to include (chart snapshots, habits performance, tasks summary, and MAD transactions).

### 2. Daily Habits Tracker
- **Week & Month Matrix Views**: Switch seamlessly between a 7-day weekly table and a full 28–31 day monthly grid with a sticky habit column for easy scrolling.
- **Full History Navigation**: Move backward or forward through past and upcoming weeks/months, or jump right back with **Today**.
- **Automatic Streaks & Progress**: Golden streak counters and dynamic **Weekly % / Monthly %** completion bars.
- **Create, Edit & Delete Habits**: Add new habits or edit existing ones (name, category, emoji) from either the Habits page or the Dashboard — keeping all completion history and streaks intact.

### 3. Daily Tasks Manager
- **7-Day Interactive Calendar Strip**: Navigate weeks with **Previous / Next / Today** controls and dot indicators for pending (gold) and completed (green) tasks.
- **Smart Carry-Over & Pinning**:
  - Unfinished tasks from earlier dates stay visible with a `Still pending` badge so nothing slips through the cracks.
  - Completing a carry-over task automatically pins it to the day you finished it (`Done Today (from YYYY-MM-DD)`) and counts it toward that day's **Tasks Completed** KPI, **Today's Momentum**, calendar indicators, and PDF report.
- **Filters & Priority Badges**: Filter by status (`All`, `Pending`, `Completed`) and priority (`High`, `Medium`, `Low`).
- **Create, Edit & Delete Tasks**: Add, delete, or edit any task's title, category, priority, and due date from either the Tasks page or Dashboard. Rescheduling regular tasks moves them cleanly to the new date while preserving pinned carry-over completion dates.

### 4. Monthly Finance Planner & Tracker (MAD)
- **Shared Plan Across All Months**: Budget categories, planned monthly limits, category colors, and base planned monthly income automatically apply across **every past, current, and future month**.
- **Separate Monthly Tracking**: Actual logged expenses and extra income stay strictly inside their own month.
- **Custom Category Colors**: Pick any color or choose from 10 curated quick presets. Colors carry through category dots, progress bars (with gold warning at ≥80% and red alert at >100%), transaction badges, the Monthly Spending doughnut chart, and the Planned vs. Actual bar chart.
- **Modifiable Transactions**: Create, **edit**, and delete income or expense entries with type and category filters. Updating a transaction's date to a different month automatically moves it to that month and recalculates all totals and charts.
- **Visual Comparison**: Built-in **Planned vs. Actual** bar chart for clear monthly budget reviews.

### 5. Design, Backup & Real-Time Cloud Sync
- **Royal Green & Gold Brand Identity**: Refined palette (`#0B3D2E` Royal Green & `#DFB93B` / `#C9A227` Gold), `Plus Jakarta Sans` typography, and a matching 2-color SVG browser favicon and sidebar logo.
- **Offline-First Storage**: Saves immediately to browser `localStorage` (`verdant_mad_v1`) with zero sign-up required.
- **JSON Export & Import**: Download full backups or restore from a `.json` file with built-in validation and confirmation.
- **Real-Time Cloud Sync (Optional)**: Sync automatically between your laptop and phone via your own free Firebase project — automatically detects **Firebase Realtime Database** (`databaseURL`) or **Cloud Firestore** (with long-polling fallback). Includes manual **Push Local → Cloud** and **Pull Cloud → Local** actions.
- **Responsive Mobile Layout**: Collapsible drawer navigation designed for both desktop and mobile screens.

---

## 🛠️ Tech Stack

No npm install, bundler, or backend server is required. Everything runs directly in the browser from a single `index.html` file:

- **HTML5 & Vanilla JavaScript** (zero framework build step)
- **[Tailwind CSS](https://tailwindcss.com/)** (CDN)
- **[Font Awesome 6.5.1 Free](https://fontawesome.com/)** icons
- **[Chart.js 4.4.1](https://www.chartjs.org/)** for interactive trend, doughnut, and bar charts
- **[jsPDF 2.5.1](https://github.com/parallax/jsPDF) & [AutoTable 3.8.2](https://github.com/simonbengtsson/jsPDF-AutoTable)** for client-side PDF generation
- **[Firebase Compat SDKs 10.12.2](https://firebase.google.com/)** (Realtime Database & Cloud Firestore) for optional multi-device sync
- **[Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans)** via Google Fonts

---

## 📂 Repository Structure

```text
verdant-app/
├── index.html          # Complete single-file Verdant web application
├── README.md           # Project overview & GitHub documentation
└── hosting_guide.md    # (Optional) Step-by-step free hosting & Firebase setup guide
```

---

## 🚀 Getting Started Locally

1. **Clone or download** this repository:
   ```bash
   git clone https://github.com/YOUR-USERNAME/verdant-app.git
   cd verdant-app
   ```
2. **Run it in your browser**:
   - Double-click `index.html`, **or**
   - Open the folder in **VS Code** and launch with the **Live Server** extension.

*(Starter sample data is pre-loaded so you can explore the charts immediately. Click **Reset Starter Data** in the sidebar anytime to restore defaults.)*

---

## 🌐 Deploy for Free on GitHub Pages

1. Push `index.html` and `README.md` to your GitHub repository (replace `YOUR-USERNAME` with your GitHub username).
2. Open your repository on GitHub and go to **Settings → Pages**.
3. Under **Build and deployment**, set:
   - **Branch**: `main`
   - **Folder**: `/ (root)`
4. Click **Save**. Within 1–2 minutes, your app will be live at:
   ```text
   https://YOUR-USERNAME.github.io/verdant-app/
   ```

### 📱 Install on Your Phone Like an App
- **iPhone (Safari)**: Open your live link → tap **Share** → **Add to Home Screen**.
- **Android (Chrome)**: Open your live link → tap the **⋮ menu** → **Add to Home screen / Install app**.

---

## ☁️ Optional: Real-Time Laptop & Phone Sync (Firebase)

Verdant works completely offline out of the box. If you want automatic live sync across your devices:

1. Create a free project at [Firebase Console](https://console.firebase.google.com/).
2. Enable either **Realtime Database** (recommended if your config contains `databaseURL`) or **Cloud Firestore** under **Build**.
3. Set database rules to allow read/write for your personal sync path (keep your **Personal Sync Key** long and secret).
4. Copy your `firebaseConfig` snippet from **Project settings → Your apps (`</>`)**.
5. Inside Verdant, click **Cloud Sync** in the sidebar, enter a strong **Personal Sync Key**, paste your `firebaseConfig`, and click **Connect & Auto-Sync**.
6. Repeat step 5 on your phone using the **exact same Sync Key and Firebase config**.

> **Zero-setup tip**: You can optionally hardcode `DEFAULT_CLOUD_SETTINGS` near the top of the `<script>` section in `index.html` for private personal deployments so any device auto-connects on load. *(Avoid committing private keys to a public repository.)*

---

## 🔒 Privacy Note

- By default, **100% of your data stays strictly in your browser's `localStorage`** — nothing is sent to any external server.
- If you enable **Cloud Sync**, data is synced only to **your own Firebase project** under your chosen Sync Key.
- Always avoid committing personal Firebase credentials or JSON backups containing sensitive financial records to a public GitHub repository.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
