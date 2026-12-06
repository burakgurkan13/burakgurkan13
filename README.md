# Hi, I'm Burak Gürkan

**Engineer and builder based in Budapest**

I build practical web apps with Grok Build, from energy-sector tools for my family's company to apps for music practice and games.

These projects are mostly automated: my own ideas, built largely by my Grok bots. The goal is to automate the whole path, from the first prompt to live releases in the app stores.

## Live apps

| App | What it does | Live |
|---|---|---|
| **MSGPOWER Pulse** | Dashboard of the Turkish power fleet and outage notices, with plant-level analysis | [msgpower-pulse.vercel.app](https://msgpower-pulse.vercel.app) |
| **Takt** | Drum and practice metronome | [taktmetronome.vercel.app](https://taktmetronome.vercel.app) |
| **Iris Move** | Gesture-controlled webcam games for fun, played with a fingertip, a blink or a head lean | [irismove.vercel.app](https://irismove.vercel.app) |
| **Chalk** | Dart scoring counter | [chalk-darts.vercel.app](https://chalk-darts.vercel.app) |

## Behind the projects

- **MSGPOWER Pulse:** the aim is to grow it into a fully live product one day, with more information and data behind it.
- **Takt:** comes from my passion for drumming, inspired by my girlfriend, who is a professional musician.
- **Iris Move:** a reality check on whether everyday device sensors and simple models are enough to make genuinely fun games.
- **Chalk:** I love playing darts and couldn't stand the poor dart counters in the app stores, so I built my own.

### More on Pulse

A public Booth of Türkiye's power and industrial plants, mapped by province and sector: [msgpower-pulse.vercel.app](https://msgpower-pulse.vercel.app).

- **What it does:** Coverage is a nationwide map you can filter by sector and tap by province. Sectors shows operating plants and installed capacity, including a fuel and process picture, and keeps pipeline capacity separate from operating figures. Storage maps licences and pre-licences by province and generation source.
- **Also in the Booth:** a Why us page for MSGPOWER, and a button into a password-locked private workspace.
- **How it works:** an installable web app. A snapshot is cached on the device, so the Booth stays usable offline. The source label shown is MSGPOWER Fleet Watch.
- **Private workspace:** tools for internal outage and fleet work, kept off the public Booth.
  - Track outage notices, grouped incidents and maintenance needs, including ranked needs and upcoming overhaul windows. Notices can be tagged by component, cause and need, and split into faults and planned maintenance.
  - Analysis reviews outages by plant type: recurring-fault patterns, the largest outages, and energy-impact estimates.
  - Fleet and Wind fleet views show plant equipment, including a wind breakdown by turbine.
  - Search the private fleet and open plant records, including working notes stored on those records.
  - Private working data is kept on this device.

### More on Takt

A practice metronome in the browser, with a Simple workspace and a Pro workspace: [taktmetronome.vercel.app](https://taktmetronome.vercel.app).

- **What it does:** choose Simple or Pro, and switch later. Each workspace keeps its own settings. Tempo runs from 10 to 400 BPM.
- **Simple:** tempo, meters and subdivisions.
- **Pro:** rudiments, custom meters, a snare mix, practice methods (mute bars, random mute, accelerando, polyrhythm), and microphone listening.
- **How it works:** both workspaces open in the browser with no account. Settings stay on this device.

### More on Iris Move

Webcam games you play with a fingertip, a blink or a head lean, plus a live Mirror, right in the browser: [irismove.vercel.app](https://irismove.vercel.app).

- **How you play:** fingertip and hand gestures (pinch, open-palm swipe, fist versus open hand), blink, or a head lean, lift and duck, with keyboard or touch as a backup. Blink is the only eye control in the games. Gaze, head pose and body pose are shown in Mirror only.
- **The nine modes:**
  - **Mirror:** live face mesh, iris rings, a gaze ray, both hands and a body skeleton
  - **Slice:** slash fruit with your index fingertip
  - **Snake:** glide toward your fingertip, or point in four directions
  - **Present:** your PDF or images; open palm, then swipe to turn; pinch to zoom
  - **Blink:** close your eyes to flap
  - **Conductor:** your hand is the baton, to Bizet's Habanera
  - **Slap:** slap or punch targets; a fist hits harder
  - **Header:** lean and lift to head a cross into the goal
  - **Troll Run:** lean, duck and jump through a cart run and a forest
- **Tech:** MediaPipe Tasks for hand, face and pose tracking, with self-hosted models, running in the browser.
- **Privacy:** camera frames, imported slides and high scores stay on your device.

### More on Chalk

A darts scorer for the pub, fast to tap and free of ads: [chalk-darts.vercel.app](https://chalk-darts.vercel.app).

- **What it does:** X01 (301, 501, 701, or a custom start) and Cricket, for 1 to 4 named players. Cricket has standard and cut-throat scoring. X01 can be straight or double in, and straight or double out, with a race in legs and optional sets.
- **Key features:** hold a number to score a double or treble. Checkout suggestions on X01. A Pub Cup mode: names in, a shuffled draw, and the winner moves on. English, Türkçe and Magyar, plus dark or light theme.
- **How it works:** add it to your home screen. It works offline, the screen stays awake while you play, and the leg is saved on this phone. A refresh will not wipe it. No account is required.

Source code for these projects is kept private. Happy to share more on request.

For the source code or more details, reach out via my GitHub profile or X.
