# Civic Guide: Election Education Assistant

A lightweight, zero-dependency website that walks first-time voters through the election process, from checking eligibility to polling day. Built for the **#PromptWars** challenge using only HTML, CSS and vanilla JavaScript. The whole site is about 32 KB, with no framework, build step or package install.

## Pages

| Page | What it covers |
| --- | --- |
| `index.html`: **Home** | "The Voting Journey" timeline (Registration → Knowledge Hub → Logistics → Impact) and quick links to find polling places on Google Maps and add Election Day to Google Calendar |
| `registration.html`: **Registration** | Eligibility checklist (age 18+, Indian citizenship, valid government ID) and a "Ready to Register?" link to the ECI Voters' Service Portal |
| `learn.html`: **Learning Hub** | Tabs on *The System* (popular vote vs. electoral systems), *The Branches* (the three branches of government) and *Polling* (a polling-booth walkthrough), plus an FAQ accordion |

## Features

- **Persistent checklist:** ticked eligibility items are saved in `localStorage` and restored on the next visit.
- **Jargon buster:** terms such as *electoral college*, *constituency*, *incumbent* and *absentee ballot* show a plain-language definition in a floating popover on hover. The definitions live in `script.js`.
- **Tabs and FAQ accordion** in the Learning Hub, written in vanilla JS.
- **Scroll effects:** a reading-progress bar, a navbar that changes on scroll, and sections that fade in with `IntersectionObserver`.
- **Responsive navigation** with a mobile hamburger menu.
- **Glassmorphism styling** with CSS custom properties, and `aria-label`s on interactive controls.

## Run locally

No install or build is needed:

```bash
git clone https://github.com/sgr-6/promptwars-election-edu.git
cd promptwars-election-edu/public
python3 -m http.server 8000
```

Open http://localhost:8000, or just open `public/index.html` in a browser.

## Deploy

Everything served lives in `public/`, so any static host works. `public/firebase.json` holds the Firebase Hosting config used for the PromptWars submission.

## Project structure

```
public/
├── index.html          # Home: voting journey timeline and Google quick actions
├── registration.html   # Eligibility checklist
├── learn.html          # Learning Hub: tabs and FAQ
├── script.js           # checklist persistence, tabs, FAQ, jargon popover, scroll effects, mobile menu
├── style.css           # shared theme and layout
└── firebase.json       # Firebase Hosting config
```

## Tech stack

HTML5, CSS3 and vanilla JavaScript (ES6). Google Fonts are the only external resource.

## License

The code is released under the [MIT License](LICENSE).
