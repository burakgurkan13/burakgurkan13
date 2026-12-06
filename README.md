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

Source code for these projects is kept private. Happy to share more on request.
