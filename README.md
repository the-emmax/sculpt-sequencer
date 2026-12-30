# Sculpt Sequencer

A phone-first app for planning, teaching, and journaling yoga sculpt classes. It gives a teacher one place to build class plans from a library of poses and exercises, reuse favorite sections across classes, glance at the plan mid-class, and log every class taught.

It installs to the Home Screen, works offline in the studio, and keeps each teacher's plans and journal private on their own device.

**[Try the live demo →](https://the-emmax.github.io/sculpt-sequencer/)** Best on a phone. It starts with sample content, and anything you make stays in your browser.

<p>
  <img src="docs/screenshots/1-classes.png" width="200" alt="Class plans list with a featured plan and a class template">
  <img src="docs/screenshots/3-side-by-side.png" width="200" alt="Sculpt series showing side 1 and side 2 variations side by side">
  <img src="docs/screenshots/5-layered-build.png" width="200" alt="Editing a layered build with pairings, side 2 swaps and cues">
  <img src="docs/screenshots/7-journal.png" width="200" alt="Teaching journal with totals, ratings and notes">
</p>

## Why I built it

Sculpt classes follow a set structure: integration, sun salutations, then strength, cardio, and core sections, closing with a stretch. Every class is a remix of that structure, and the details matter. Each pose has its own exercises, side 2 often swaps a move, and exercises get layered on top of each other. I was keeping all of that in notes apps and memory, so I built a tool shaped around how a sculpt class is actually put together.

## Features

**Planning**
- **Block-based class plans.** A class is a sequence of sections (Integration, Sun A, Sun B, Sculpt Series, Squats, Cardio, Core, Surrender and more), and the middle sections can be reordered.
- **Smart suggestions.** The library knows which poses flow into which and which exercises are done in which pose. Adding a step suggests what fits right there, and the app learns new relationships as you build.
- **Each-side groups.** Write a sequence once, mark the moves that change on side 2, and see both sides next to each other.
- **Layered builds.** Teach move A, add move B, with cue tags (2-count, Tempo, Hold, Pulse…) on each layer.
- **Drag and drop** to reorder steps, including moving them into and out of each-side groups.

**Reuse**
- **Saved blocks.** Keep a bank of favorite sections by category and swap one into any class in two taps.
- **Build a class from blocks.** Pick a saved block for each section; anything you skip comes from the template.
- **Sun B from Sculpt.** Generate a matching warm-up flow from a sculpt series' poses, linked so you're told when the source changes.
- **Compare two classes** section by section, with differences highlighted.

**Teaching and journaling**
- **Start class** logs the class automatically. Afterward, add a rating (Loved it, Felt good, Room to grow) and notes.
- **Teaching totals** for classes and hours, useful for training applications.
- **"Last taught" dates** on every plan.
- **Theme and playlist link** at the top of each plan.

**Built for real use**
- **Installable PWA** that works offline.
- **Private by default.** Data stays on the device, with backup and restore through a file.
- **In-app feedback** form.
- **Featured plans shelf** that teachers can teach as written or duplicate to make their own.

## How it's built

- **One HTML file, plain JavaScript, no build step and no dependencies.** Easy to host anywhere and easy to read.
- **On-device storage** with one record per plan, block, and journal entry, so a save never rewrites everything.
- **Starter content** (library, template, sample class, sample blocks) is embedded in the page. On first open it's copied into the teacher's storage, and later versions add new items without overwriting anyone's edits. A readable copy lives in [`data/starter.json`](data/starter.json).
- **Service worker** (`sw.js`) fetches the newest page when online and serves the cached one offline.
- **Netlify Forms** for feedback. On other hosts the button fails gracefully.

The app was first prototyped inside Claude as a shared artifact, then ported to a standalone app so other teachers could use it.

## Run it locally

```bash
git clone https://github.com/the-emmax/sculpt-sequencer.git
cd sculpt-sequencer
python3 -m http.server 8000
```

Then open http://localhost:8000. Offline support only switches on over HTTPS, so it's skipped locally.

## Deploy

The app is static, so any static host works:

- **Netlify:** drag the folder onto app.netlify.com/drop. Enable form detection under Forms to receive feedback.
- **GitHub Pages:** Settings → Pages → deploy from the `main` branch, root folder.

## Roadmap

- **Shared plan library:** sign-in, browse everyone's plans, copy any into your own collection.
- **Curated featured section** editable only by the author.
- **Sync across devices,** with journals staying private.
- **Class mode:** a full-screen, one-section-at-a-time view for teaching, with side 1 and side 2 split.
- **Exportable teaching-hours report.**

## Project structure

```
index.html            the app (UI, logic, styles, embedded starter content)
sw.js                 offline support
manifest.webmanifest  Home Screen install
icons/                app icons
_headers              cache rules for Netlify
data/starter.json     readable copy of the starter content
docs/screenshots/     README images
```
