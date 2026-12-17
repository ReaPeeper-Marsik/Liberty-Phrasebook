# ER:LC Dispatch

A single-page MDT (Mobile Data Terminal) reference tool for ER:LC roleplay servers in Liberty County. It gives roleplayers quick access to radio 10-codes, response codes, and ready-to-use roleplay phrases for each department.

## Features

- **Department selection:** Police, Sheriff, DOT, Fire & EMS, and Civilian.
- **Situation filters:** Narrow phrases by scenario, such as Traffic Stop, Pursuit, Shootout, Arrest / Search, Crash, or Dispatch / Comms. Available filters depend on the selected department.
- **Search:** Find phrases, codes, and roleplay actions by keyword.
- **10-Codes reference:** Standard 10-codes and response codes. Click any code to copy it to the clipboard.
- **Custom phrases:** Add your own phrases with a department, situation, title, and text (including `/me` roleplay actions). Custom phrases are saved in the browser's localStorage.
- **Responsive layout:** Works on desktop and mobile.

## Usage

1. Open `index.html` in any modern browser. No build step or installation is needed.
2. Pick a department and, optionally, a situation.
3. Click a phrase card to copy it, or use the search bar to find one.
4. Open **10-Codes** to browse the code reference.
5. Click **Add Phrase** to save a custom phrase.

## Tech Stack

- HTML5 and vanilla JavaScript
- [Tailwind CSS](https://tailwindcss.com) (CDN)
- Google Fonts: Inter and JetBrains Mono

## Project Structure

```
.
└── index.html   # Entire app: markup, styles, and logic in one file
```

## Customization

Roles, situations, and default phrases are defined in the `ROLES` and `DEFAULT_PHRASES` arrays in the script section of `index.html`. To add a phrase, append an object with `id`, `role`, `situation`, `title`, and `text`.

## Disclaimer

This is an unofficial fan-made tool for roleplay purposes. It is not affiliated with or endorsed by Roblox, ER:LC, or any server or community. Liberty County is a fictional setting.

## License

Specify a license here (for example, MIT).
