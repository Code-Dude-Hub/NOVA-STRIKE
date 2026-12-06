# NOVA-STRIKE
A retro arcade shooter reimagined in 3D — built with Three.js, all in one HTML file. Defend deep space across 24 waves, fight bosses every 6 waves, and climb the local high-score board.

🎮 How to Play
Key	Action
WASD or Arrow keys	Move the ship
Space	Fire
Esc	Pause — opens the in-game menu (difficulty, high scores)
S	Settings / difficulty / high scores
Enter	Start / restart
<img width="2052" height="1160" alt="novastrike" src="https://github.com/user-attachments/assets/c668565e-c316-47e0-a09b-9790cc3c6a99" />


Survive 24 waves — each wave is named after a real space navy rank, from CADET to SUPREME MARSHAL.
A boss appears every 6 waves and gets stronger each time. Watch the health bar!
Enemies drop power-up pickups that magnetically fly to your ship:
🔵 RAPID FIRE — faster shooting
🟡 SPREAD SHOT — up to triple shot
🟢 SHIELD — absorbs one hit
🟣 SPEED UP — faster movement

<img width="2097" height="1242" alt="novasrtikeplaay" src="https://github.com/user-attachments/assets/b461df68-4752-4a95-8fe2-74e1c4c36c17" />

⚙️ Difficulty
Choose in the settings menu or the pause menu (saved in your browser). Changing difficulty mid-run applies from the next wave:

Mode	Lives	Enemies	Bosses
🟢 EASY	5	Slower	Weaker
🟡 NORMAL	3	Standard	Standard
🔴 HARD	2	Fast + aggressive	Heavier fire

🏆 High Scores
Top scores are stored locally in your browser (localStorage) — no account, no server.
Enter a call sign of up to 8 letters when you make the top 10.
Top 5 shown on the title screen, full top 10 in settings.

Mobile 📱 — touch controls are built in:

Touch	Action
Drag anywhere	Move the ship
(automatic)	Firing is automatic while you drag
Tap ⏸ button	Pause — opens difficulty + high scores
Tap anywhere	Start


🛠️ Tech
Three.js r160 (loaded from CDN — the only dependency)
WebAudio API for all sound effects (synthesized — no audio files)
Canvas-generated glow textures, additive sprite lighting, particle explosions
Zero build tools, zero framework — one HTML file


📜 License
Attribution-NonCommercial 4.0 International (CC BY-NC 4.0) — you're free to play, share, and modify it, with credit to the original author, but not for commercial use.

Full license text: https://creativecommons.org/licenses/by-nc/4.0/

🖖
