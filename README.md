# Big Moves

A phone-based movement and memory game for people with Parkinson's. The phone's front camera tracks the player's upper body, and the player reaches toward shapes shown on the screen. It is a single file (`index.html`) with no build step, no account, and no app to install.

**Not a medical device.** It is a low-stakes way to practise reaching and remembering. It does not treat or diagnose anything. Ask a physical therapist or neurologist to review the setup, especially the standing option, before regular use.

## The games

### Reach
Orange circles appear one at a time. Reach for each one with either hand before it fades away.

- **Levels never end.** Level 1 needs 6 reaches, and each level adds 2 more, up to 20 per level.
- **Each level is harder:** circles get smaller, appear farther out, and last a little less time. Two circles appear at once from level 8, and three from level 15.
- **Time to reach each circle:** 8 seconds at level 1, dropping by a quarter of a second per level to a minimum of 4 seconds. Extra time is added when several circles are on screen. A shrinking ring shows how much time is left.
- **Missing a circle costs nothing.** It fades and the next one appears.
- **Points:** 3 points for reaching it in the first quarter of its time, 2 in the second quarter, 1 after that.

### Memory
Five coloured shapes (red circle, blue square, green triangle, yellow star, purple diamond) are spread around the player. A large "WATCH THE SHAPES" banner appears first, then the shapes light up in a pattern. Reach for them in the same order.

- The first pattern has 4 shapes, and every completed pattern adds one. There is no limit.
- Playback gets faster as patterns get longer.
- A wrong shape replays the same pattern after another warning banner. There is no penalty.
- A touch counts after the hand rests on a shape for about a quarter of a second.
- 1 point for each correct shape.

## Safety

The game assumes nobody else is present, so it keeps things supported.

- **Sitting:** a sturdy chair with arms, against a wall, feet flat on the floor.
- **Standing:** stand right at a solid counter and hold it with one hand. Reach with the other.
- Keep the phone within reach so you can call someone.
- Skip a session if dizzy, very tired or unsteady, and stop if anything hurts.
- The standing option limits how far the shapes can be.
- There is no mandatory rest break. The **Rest** button is always on screen, and the game pauses if you switch to another app.

## Setting up the phone

1. Open the game's https link in Safari (iPhone) or Chrome (Android).
2. Allow the camera when asked.
3. Prop the phone upright at chest height, about 1.5 metres away, so your head, shoulders and hands are in view.
4. Pick Reach or Memory, sitting or standing, and a starting reach distance (Shorter or Longer; the default is 1.1).
5. Tap **Start**. The first load downloads the tracking model and can take a few seconds.

On iPhone, Safari's Share menu, then **Add to Home Screen**, puts an icon on the home screen.

## Scores, saving and the leaderboard

- Enter a first name or nickname on the start screen.
- The phone saves, in its own browser: the name, the reach distance setting, points for today and the last 7 days, and each name's best score for each game.
- Always use the same phone and browser, or the saved scores will not be there. Clearing the browser's website data erases them.
- Without setup, the leaderboard shows only scores from that device.

### Sharing the leaderboard between phones
This needs a free online database. The game supports Firebase Realtime Database.

1. At console.firebase.google.com, create a project (analytics can be skipped).
2. Choose **Build**, then **Realtime Database**, then **Create database**.
3. On the **Rules** tab, allow read and write on `scores`, then publish. (Test mode switches itself off after 30 days, so set the rules yourself.)

   ```json
   { "rules": { "scores": { ".read": true, ".write": true } } }
   ```
4. Copy the database address from the top of the **Data** tab. It starts with `https://` and ends in `firebaseio.com` or `firebasedatabase.app`.
5. In `index.html`, find the line `const DB_URL = '';` and paste the address between the quotes, with no trailing slash. Upload the file again.

Each player's best score per game is stored under their name, and the top 10 are shown for each game. Names are public. With these open rules, anyone who has the link could write false scores, so use it with people you trust.

## Hosting on GitHub Pages

1. Create a public repository and upload `index.html` (and this README).
2. Go to **Settings**, then **Pages**. Under Source, choose **Deploy from a branch**, set the branch to `main` and the folder to `/ (root)`, and save.
3. After a minute or two the link appears, like `https://yourusername.github.io/your-repo/`.

To update the game, upload a new `index.html` with the same name.

## Privacy

Camera video is processed on the phone and is never uploaded or recorded. The only data sent anywhere is the player's name, best score and level or pattern length, and only if a leaderboard database has been set up.

## Troubleshooting

| Message or problem | What to try |
| --- | --- |
| "Could not load the tracker runtime files" or "tracking model file" | Open the page's https link in Safari or Chrome, not inside another app or a preview. Turn off any VPN or content blocker. Try another network. |
| "This page cannot use the camera here" | The page must be on https and opened directly in the browser, not as a saved file. |
| "Camera access is blocked" | Allow the camera for the site in browser or phone settings, then reload. |
| "Another app is using the camera" | Close video calls or other camera apps. |
| "Move back until your head, shoulders and hands show" | Move the phone farther away or raise it, and make sure the room is lit. |
| Circles or shapes are hard to hit | Press **Shorter** on the start screen, or check that the phone is at chest height and steady. |

## Under the hood

- One `index.html`, plain JavaScript, no build step.
- Body tracking: MediaPipe Pose Landmarker (lite model, `@mediapipe/tasks-vision` 0.10.14), loaded from jsDelivr and Google storage on first use. It uses the shoulders and wrists only.
- Font: Atkinson Hyperlegible from Google Fonts, with system fonts as a fallback.
- Settings worth knowing about in the script: `need()` (reaches per level), `dist()` (how far circles appear), `life()` (time per circle), `PADS` (memory shape positions) and `DB_URL` (leaderboard).

## Known limits

- Tracking depends on lighting and on how much of the upper body is in view. Loose or very dark clothing can reduce accuracy.
- Touches are judged in the camera's flat view, not in 3D, so a hand in front of a shape on screen counts as touching it.
- Phone vibration on a successful reach works on Android but not on iPhone.
- There is currently no sound.
