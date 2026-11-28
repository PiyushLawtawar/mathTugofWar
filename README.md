# Maths Tug of War 🪢

**▶ Play it now: https://math-tug-of-war-wheat.vercel.app**

A fast, noisy, two-team maths game for primary classrooms. Both teams solve
sums **at the same time**, each on their own keypad, and every right answer
pulls the rope towards their side. No waiting for turns: the quicker, more
careful team wins.

It's a single HTML file. No install, no accounts, no internet needed once
it's open.

## How to play

1. **Set up:** name the two teams and pick each team's class (standard 1–5).
   Optionally choose a topic and the game time (1, 1½, 2 or 3 minutes).
2. **Solve your sum:** each team gets its own question on its own side.
3. **Tap the answer:** it checks itself as soon as enough digits are typed.
   - ✅ Right: the rope moves one step towards your team.
   - 🔥 Three right in a row: a **power pull** moves it two steps.
   - ❌ Wrong: the keypad shakes. Clear it and try again; nothing is lost.
4. **Win** by pulling the yellow ribbon into your colour, or by having it on
   your side when the time runs out.

## What each class practises

Questions roughly follow the NCERT / CBSE primary maths sequence:

| Class | Practises |
|---|---|
| 1 | Add and subtract within 20 |
| 2 | 2-digit add and subtract, times tables 2 to 5 |
| 3 | Numbers up to 999, tables 2 to 10, simple sharing, missing numbers |
| 4 | Bigger add/subtract, 2-digit × 1-digit, division |
| 5 | Thousands (round numbers), 2-digit × 2-digit, 3-digit ÷ 1-digit |

Two teams can play at **different classes**, so an older and a younger group
can play fairly against each other. Questions also adjust as you play: a hot
streak moves a team up a difficulty step (★★☆), and repeated mistakes move it
back down.

Topic filter: **Everything**, **+ Add**, **− Subtract**, **× Multiply**,
**÷ Divide** or **? Missing number**. Only topics both chosen classes cover
can be picked.

## Ways to play

- **Classroom screen / smartboard:** each team comes up to its own keypad.
- **Tablet face-to-face:** tick *Face-to-face* in setup, lay the tablet flat,
  and players sit on opposite sides. One keypad is flipped to face them.
- **Laptop:** Team 1 types on the number row, Team 2 on the numeric keypad
  (or a plug-in USB number pad). Backspace undoes a digit.

Both teams can tap at exactly the same moment on a touch screen.

### Two devices (e.g. a laptop and a phone)

Each team plays on its own device, anywhere with internet:

1. On the first device, choose **🌐 Two devices** in setup, set both team
   names and classes, and tap **Create a room**. This device plays the first
   (orange) team.
2. A 5-letter **room code** and a **QR code** appear.
3. On the second device, scan the QR code, or open the game and tap
   **Join a game** and type the code. It plays the second (blue) team.
4. When it says the other device has joined, tap **Start the game**.

Each device shows only its own team's question and keypad. The rope, scores
and timer stay in sync on both. Either device can pause. If one device loses
its connection, the game pauses and a banner says so; it can carry on once
the device is back. The first device runs the timer and decides the winner,
so both screens always agree.

During the game you can **pause**, turn **sound** on or off, and switch
between **light and dark** themes. At the end, each team sees how many it got
right, its best streak and the difficulty it reached.

## Run it locally

No install or build is needed: the whole game is `index.html`.

**Option 1, just open it:** double-click `index.html`, or drag it into any
modern browser (Chrome, Edge, Safari or Firefox).

**Option 2, serve it** (handy for testing on a tablet or phone on the same
Wi-Fi):

```bash
git clone https://github.com/PiyushLawtawar/mathTugofWar.git
cd mathTugofWar
python3 -m http.server 8000
```

Then open http://localhost:8000 on your computer, or
`http://<your-computer's-IP>:8000` on the tablet.

## Deploying to production

The live site, https://math-tug-of-war-wheat.vercel.app, is hosted on
[Vercel](https://vercel.com) as a static site (Vercel project:
`math-tug-of-war`). Vercel serves `index.html` as-is, with no build step.

### One-time setup (per computer)

You need [Node.js](https://nodejs.org) installed, then log in and link this
folder to the existing Vercel project:

```bash
npx vercel login
npx vercel link --project math-tug-of-war
```

Linking creates a local `.vercel/` folder (and may create `.env.local`). Both
are in `.gitignore`. Never commit them.

### Publishing a change

1. Edit `index.html` and check it locally (see *Run it locally*).
2. Save the change to GitHub:

   ```bash
   git add -A
   git commit -m "Describe your change"
   git push
   ```

3. Deploy to production:

   ```bash
   npx vercel --prod
   ```

   When it finishes, it prints the production URL. Open it and check your
   change is live.

To try a change online **without** touching the live site first, run
`npx vercel` (no `--prod`). That gives you a private preview URL.

### Optional: deploy automatically on every push

In the Vercel dashboard, open the `math-tug-of-war` project → **Settings →
Git** → connect the `PiyushLawtawar/mathTugofWar` repository. After that,
every push to `main` goes live automatically, and step 3 above is no longer
needed.

## Tech notes

- Plain HTML, CSS and JavaScript in one file; no build step or dependencies.
- Sound effects are generated in the browser (Web Audio API), with no audio
  files.
- The only external request is the "Baloo 2" font from Google Fonts. Offline,
  the game falls back to a system font and works the same.
- Respects the device's reduced-motion setting.
- One-device play needs no network and sends nothing anywhere.
- Two-device play uses [Supabase Realtime](https://supabase.com/docs/guides/realtime)
  *broadcast* channels (project `wgsvduftpubnfyyehsxm`) to pass small game
  messages between the two devices. No database, no accounts, nothing is
  stored. The key in `index.html` is Supabase's *publishable* key, which is
  designed to be public. The Supabase and QR-code libraries load from
  jsDelivr; if they can't load, one-device play still works.
- No tracking and no accounts.
