# 📌 Annoying Cookie Consent

A playful cookie-consent modal that appears after a short delay and makes the "Decline" button harder to click. After submission, the page shows a fake loading state before revealing a humorous final message.

Project from the [Scrimba Fullstack Developer Path](https://scrimba.com/fullstack-path-c0fullstack) (*JavaScript Fundamentals* module).

![Screenshot of the Annoying Cookie Consent page](./images/bugatti.jpg)

## ✨ Features

- The consent modal appears automatically after **1.5 seconds**
- The close button is disabled until the form submission sequence finishes
- Hovering over **Decline** reverses the order of the modal buttons
- The form collects a full name and email address
- Submitting the form shows a simulated upload and sale process
- The final message displays the user's name and a humorous pirate GIF

## 🧩 Run the project locally

No build step or package installation is required:

1. Download the project: **Code → Download ZIP** on this page, then unzip it, or clone it:
   ```bash
   git clone https://github.com/Hushhhy/AnnoyingCookieConsent.git
   ```
2. Open `index.html` in a browser.

You can also open the project with the Live Server extension in VS Code for a smoother development experience.

## 🛠️ Built with

- HTML5
- CSS3
- Vanilla JavaScript (no framework, no library)

## 🧠 What I practiced

- Selecting page elements with `document.getElementById()`
- Delaying actions with `setTimeout()`
- Listening to events with `addEventListener()`
- Handling form submissions with `submit` and `preventDefault()`
- Reading form values with `FormData`
- Updating content dynamically with `innerHTML` and `innerText`
- Toggling CSS classes with `classList.toggle()`
- Styling fixed modals and interactive states with CSS

## 📁 Project structure

```
AnnoyingCookieConsent/
├── index.html
├── index.css
├── index.js
└── images
    ├── bugatti.jpg
    ├── loading.svg
    └── pirate.gif
```

## 🙏 Credits

- Project brief and design: [Scrimba](https://scrimba.com)
- Built by [Alexis Carpentier](https://github.com/Hushhhy)
