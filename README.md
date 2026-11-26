# Simple Notes App

A small notes app built with plain HTML, CSS and JavaScript. Write a title and some text, save it as a note card, delete notes you no longer need, and switch between light and dark mode. No frameworks and nothing to install.

<img src="Screenshot 2026-11-26 at 06.47.58.png">
<img src="Screenshot 2026-11-26 at 06.48.14.png">

**Live demo:** https://ademola-o.github.io/Simple-Notes-App-Project/ 

## Features

- **Write notes** with a title and content
- **Empty notes are rejected** with a message asking you to fill in both boxes
- **Note cards** appear on the page as soon as you save, with a short slide-in animation
- **Delete notes** with the ✕ button, with a fade-out animation
- **Dark and light mode,** remembered the next time you visit
- **Responsive layout** that works on desktop and mobile

## Built with

- HTML5
- CSS3: variables for theming, transitions, keyframe animations and `clamp()` for fluid text sizes
- JavaScript (no libraries)
- Browser `localStorage` (for the theme preference)

## Project structure

```
Simple-Notes-App/
├── index.html      The page structure
├── style.css       All styling, including the light and dark themes
├── notesApp.js     All the logic
└── README.md
```

## Running it

There's no build step and no server needed. Download or clone the project and open `index.html` in your browser.

## How it works

1. `saveNote()` reads the title and content, trims extra spaces, and shows an alert if either box is empty.
2. It builds a new `<div class="note">` with `createElement`, fills it with the title, the text and a delete button, and adds it to the page with `appendChild`. Then it clears both boxes.
3. `deleteNote()` finds the note with `closest(".note")`, adds a class that plays a fade-out animation, and removes the note when the `animationend` event fires.
4. `toggleTheme()` toggles a `dark` class on the page, saves the choice in `localStorage` and swaps the icon. The saved theme is applied when the page loads.

**Design choice:** all the colours are CSS variables. The dark theme redefines the same variable names under `body.dark`, so switching theme only needs one class to be toggled and no individual element has to change.

## Known limitations

- Notes are not saved. They disappear when the page is refreshed. Only the theme preference is remembered.
- Note text is currently inserted with `innerHTML`. It should use `textContent` so typed text can never be treated as code.
- New notes are added to the bottom of the list, not the top.
- The ✕ delete button and the note header have no custom styling yet, so the button shows in the browser's default style.
- There is no message when the notes area is empty.

## Ideas for next steps

- [ ] Save notes with `localStorage`
- [ ] Switch to `textContent` for note text
- [ ] Style the delete button and the note header
- [ ] Unique ids for each note
- [ ] Edit existing notes
- [ ] Search notes
- [ ] Timestamps, and newest notes first
- [ ] A more polished visual design (see the updated version of this project)

## What I learned

- Building page elements with `createElement` and `appendChild`
- Finding related elements with `closest()`
- Waiting for the `animationend` event before removing an element
- Theming with CSS variables and a single toggled class
- Remembering a preference with `localStorage`
- Fluid, responsive sizing with `clamp()` and `max-width`

## Author

Ademola Okesanjo ([GitHub](https://github.com/Ademola-O) · [LinkedIn](https://www.linkedin.com/in/ademola-o-400802130/))
