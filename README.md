# Tilaok

A mobile app prototype for small layer-hen farms in the Philippines. It helps owners and caretakers catch heat stress and egg-output drops early, track feed stock, and tag individual hens with QR leg bands.

**Live demo:** https://cristineannego.github.io/techno-tilaok/

Built by Group 4 for a Technopreneurship course. The data is mock data, apart from the live weather for Nagcarlan, Laguna.

This is **v4**, built from the form-test feedback: the daily log is kept on the phone when there's no signal, a draft survives leaving the screen, the egg-drop and order-by wording is plainer, the chart shows one line at a time, a missing-log reminder appears after 4 PM, and a **Filipino | English** switch sits on the login screen and in the side menu. Earlier versions are tagged in git (`v3`).

## Run it locally

The whole prototype is one file, `index.html`, with no build step. Open it in a browser.

Camera QR scanning needs HTTPS or `localhost`, so to test it, serve the folder:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Folders

```
index.html            the prototype (GitHub Pages serves it from the root)
assets/img/           photos used by the prototype (hens, egg, feeds)
docs/
  vision/             what the app is meant to be: spec, briefs, decisions
    sources/          course documents and the submitted Week 4 spec
    feedback/         form-test feedback analysis
    screenshots/v2/   the previous version, screen by screen
  agents/             how coding agents use this repo's issue tracker and docs
.claude/skills/       UI design guidelines used when changing the prototype
CLAUDE.md             instructions for coding agents
```

Start with [`docs/vision/README.md`](docs/vision/README.md) to see what the app is for and how the prototype compares to the plan.
