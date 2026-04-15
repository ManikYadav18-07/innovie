# 🌿 FocusFlow Arena

FocusFlow Arena is a gamified, privacy-first study timer designed to help users maintain deep work sessions. By combining a classic Pomodoro-style countdown with distraction detection, visual analytics, and a competitive leaderboard, FocusFlow transforms studying into an engaging, rewarding experience.

## ✨ Key Features

* **Gamified Focus Timer:** Set custom focus durations (hours and minutes). Completing sessions successfully rewards you with points and levels you up.
* **Strict Distraction Detection:** * **Tab-Switching Penalty:** Automatically detects when you leave the tab, deducting points from your Focus Score and logging a distraction.
    * **Inactivity Tracker:** Monitors mouse and keyboard movement. Over 30 seconds of inactivity triggers a distraction penalty.
* **Dynamic Leaderboard:** Compete against other users in the "Arena" to see who can maintain the highest focus score and accumulate the most points.
* **Visual Progress Tracking:** Features a built-in weekly trend chart using Chart.js to visualize your focus consistency over time.
* **Real-time Feedback:** Dynamic tips and warnings alert you if your focus score is dropping too fast or if too many distractions are detected.
* **Modern Glassmorphism UI:** Built with Tailwind CSS, featuring a sleek dark mode theme, blur effects, and smooth transitions.

## 🛠️ Tech Stack

* **HTML5**
* **Tailwind CSS** (via CDN for rapid styling)
* **Vanilla JavaScript** (DOM manipulation and timer logic)
* **Chart.js** (Data visualization)
* **FontAwesome** (Icons)
* **Google Fonts** (Inter font family)

## 🚀 Getting Started

Since this project is contained entirely within a single file, setup is instantaneous.

1. Clone or download this repository.
2. Open `index.html` in any modern web browser (Chrome, Firefox, Safari, Edge).
3. Set your username by clicking the user icon in the top right.
4. Input your desired focus time and click **Start Focus**.

## 🧠 How It Works (Under the Hood)

* **Local Storage:** Your username and total points are saved to the browser's `localStorage` so you don't lose progress between sessions.
* **Inactivity Logic:** The app listens for `mousemove`, `keydown`, and `click` events to reset a timestamp. A `setInterval` loop checks if the time since the last activity exceeds 30,000ms.
* **Visibility API:** Uses the `visibilitychange` event listener to track when the document becomes hidden (e.g., switching tabs or minimizing the browser), immediately triggering a penalty.

## 🔮 Future Improvements

*(Areas for future development based on the current codebase)*

* **Session Validation:** Currently, the end-of-session win/loss state is determined by RNG (`Math.random() > 0.5`). This should be updated to evaluate the user's final `focusScore` to determine if the session was a success.
* **Persistent Leaderboard:** Connect the static leaderboard array to a backend database (like Firebase or Supabase) to enable real multiplayer competition.
* **Dynamic Charting:** Replace the hardcoded Chart.js data with actual daily session logs stored in `localStorage` or a database.
