Puzzle Game (3×3 Sliding Tiles)
A minimal 3×3 sliding puzzle built with HTML/CSS/JS. Arrange the scrambled tiles to rebuild the picture (or numbers). Tracks moves and time, with pause and restart.

🎮 How to Play
The board is a 3×3 grid with 8 tiles and 1 empty space.

Click a tile that’s adjacent to the empty space to slide it into the gap.

Keep sliding tiles to recreate the correct order (1→8) or the original image.

When all tiles are in order and the empty slot is bottom-right, you win. 🎉

🏆 Win Condition
The puzzle is solved when the internal tile order is [1,2,3,4,5,6,7,8, empty] from left to right, top to bottom.

You’ll see the Win screen with your final moves and time.

⌨️ Controls
Click a tile next to the blank to move it.

Pause button: freeze the timer and show the overlay.

Restart button: reshuffle and start fresh.

📦 Project Structure
Copy
Edit
puzzle-game/
├─ index.html
├─ style.css
├─ script.js
└─ assets/
   ├─ tile1.png
   ├─ tile2.png
   ├─ ...
   └─ tile8.png
If you don’t add images, tiles show big numbers by default—still fully playable.

🖼️ Using Your Own Art (Adobe XD → Web)
Design a single image at 900×900 or 960×960 (square).

Slice it into 8 equal tiles (ignore the 9th—blank).

Export PNGs as:

bash
Copy
Edit
assets/tile1.png ... assets/tile8.png
where tile1 is the top-left piece and tile8 is the bottom-middle piece.

🚀 Run Locally
Open index.html in your browser
or

Use VS Code’s Live Server extension → “Open with Live Server”.

🌍 Share with Friends (Free Hosting)
GitHub Pages

Push the folder to a public GitHub repo.

Settings → Pages → Branch: main, Folder: /root, Save.

Share the link: https://<username>.github.io/<repo>/

Netlify (drag & drop)

Create a Netlify account.

Drag the folder onto the dashboard.

Share the generated https://*.netlify.app link.

⚙️ Config Notes
script.js has a flag:

js
Copy
Edit
const USE_IMAGES = true; // set to false to force numeric tiles
Board size is fixed to 3×3 in this version for simplicity:

js
Copy
Edit
const SIZE = 3;
🧠 Solvability (Optional Nerd Corner)
Classic sliding puzzles have solvable/unsolvable states based on parity. The current shuffle is random (fast and fun). If you need guaranteed solvable shuffles later, we can add a quick parity check and swap two tiles when needed.

🐞 Troubleshooting
Tiles don’t show images: check file names (tile1.png … tile8.png) and path (assets/).

Clicks do nothing: make sure JavaScript is loading (open DevTools → Console for errors).

Layout looks tiny/huge: CSS uses responsive sizing; try desktop zoom 100% or view on mobile width.

🛠️ Tech Stack
HTML5, CSS3, Vanilla JS

No frameworks. Zero build step.

📌 Roadmap (If you want to extend)
4×4 / 5×5 modes

Sound effects & subtle animations

“Show Preview” button of the completed image

Best time / least moves leaderboard (localStorage)

Touch drag support