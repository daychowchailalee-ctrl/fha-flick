# Cap Flick (ดีดฝาข้ามฝั่ง)

A fast-paced, single-file HTML5 Canvas tabletop game inspired by sling puck. Play locally with a friend on one touch screen or challenge 3 levels of AI bots. Pull back, aim, and flick your bottle caps through the sliding gap—first side to clear all caps wins the round!

## ✨ Features

- **Single-File & Zero Dependencies:** Runs purely on HTML, CSS, and Vanilla JavaScript (HTML5 Canvas).
- **Local Multiplayer & AI Bots:** Play 2-player on the same device (portrait or landscape) or test your skills against Easy, Medium, and Hard bots.
- **Best-of-3 Match System:** First player to win 2 rounds takes the match, with a 90-second timer and sudden-death cap reduction.
- **Bank Shot Gate Lock:** Bounce a cap off the side wall through the gap to earn a power-up button that temporarily locks the center gate shut for 3 seconds.
- **Responsive Orientation:** Automatically adjusts for portrait (top vs. bottom) and landscape (left vs. right) tabletop play.

## 🗺️ Maps

1. **Classic (คลาสสิก):** A moving center gap that changes speed and direction.
2. **Peg Forest (ป่าหมุด):** Navigate around wooden pegs for tricky ricochet angles.
3. **Ice Rink (ลานน้ำแข็ง):** Low friction where caps glide smoothly across the board.
4. **Two Gates (สองประตู):** The gap switches sides periodically with a visual warning.
5. **Strong Wind (ลมแรง):** Shifting crosswinds push moving caps off course.

## ⚡ Power-Up Caps

Special caps spawn randomly during the match to shake up the board:

- **Rocket (จรวด):** High-speed cap that curves toward the gap (20% chance to spawn as a *Defective Rocket* that goes wild after bouncing or crossing!).
- **Ghost (ผี):** Phases straight through the center wall without hitting it.
- **Split (แตกตัว):** Splits into two smaller, lighter caps on collision.
- **Bomb (ระเบิด):** Starts a 3-second countdown when flicked, blasting nearby caps away.
- **Magnet (แม่เหล็ก):** Pulls allied caps on your side toward it for a few seconds.
- **Ice (น้ำแข็ง):** Freezes the opponent's side for 2 seconds upon crossing the center line.
- **Zap (สายฟ้า):** Fast homing cap that shocks an enemy cap on hit, making it heavier and slower.

## 🕹️ How to Play

1. **Pull & Flick:** Touch/click any cap on your side, pull back to aim, and release to launch.
2. **Gate Lock:** When you earn the golden button behind your edge, tap it to lock the center gap for 3 seconds.
3. **Win Condition:** Clear all caps from your side to win the round. Win 2 rounds to become the champion!

## 🧪 Sandbox / Lab Mode

Click the subtle **ทดลอง (Lab)** button on the title screen to freely spawn any power-up cap, test heavy caps, switch spawn sides, grant gate-lock power, or clear the board without timers.

## 🚀 Running Locally

No build step or server required! Simply download the file and open `index.html` in any modern web browser or mobile device.

### Deploying to GitHub Pages

1. Rename `ดีดฝาข้ามฝั่ง 2.html` to `index.html`.
2. Push it to your GitHub repository.
3. Go to **Settings → Pages**, select your main branch as the source, and save. Your game will be live and playable right in the browser!

## 🛠️ Tech Stack

- HTML5 Canvas 2D API
- Vanilla JavaScript (ES6+)
- CSS3 (Flexbox, Media Queries, Safe-Area Insets)
- [Mitr](https://fonts.google.com/specimen/Mitr) Google Font
