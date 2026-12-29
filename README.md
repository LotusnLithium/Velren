# Velren

**Learn Boldly. Create Freely.**

Velren is a creative playground for curious minds. Students learn a skill in a workshop or course, build something real with a team, and can go on to an internship.

**Website:** https://lotusnlithium.github.io/Velren/

> **Status:** getting ready to launch. The sessions, dates, prices and internship roles on the site are samples until they are confirmed.

## What's on the site

| Page | What it does |
|---|---|
| Explore | Search every session, and filter by topic or type |
| Workshops | Short, hands-on sessions of 3 hours to 1 day |
| Courses | Project-based courses of 3 to 8 weeks |
| Build Together | Small teams make a project in four weeks |
| Intern | Open roles and how selection works |
| About, Contact, Policies | The team, how to reach us, and our rules |
| Get Started | The sign-up form |

Other features:

- Works on phones, tablets and laptops
- Each session has its own link to share
- Past sessions disappear by themselves
- Sign-ups are saved and answered by email automatically
- Animations switch off for visitors who prefer less motion

## Built with

- HTML, CSS and JavaScript in a single file, with no framework and no build step
- SVG for the logo and all the artwork
- Google Fonts: Bricolage Grotesque and Outfit
- Google Apps Script, Google Sheets and Gmail for sign-ups
- GitHub Pages for hosting

## Files

```
index.html   The whole website
README.md    This file
```

## Run it on your computer

1. Download or clone this repository.
2. Open `index.html` in a browser.

The sign-up form is connected to the real Velren inbox, so please don't send test sign-ups from a copy.

## Change the content

Everything is in `index.html`. Search for these names:

| Search for | What you can change |
|---|---|
| `const VELREN` | Contact details, sign-up link and social links |
| `const D=[` | Workshops and courses: name, date, length, price and description |
| `const INFO` | Time, place and seats for each session |
| `const R=[` | Internship roles |

If you rename a session, use the same new name in the sign-up script and in the Sessions tab of the Google Sheet, or its emails won't work.

After you commit a change to `main`, the website updates in a few minutes.

## How sign-ups work

1. A student fills in the form on the website.
2. Google Apps Script saves the details in a private Google Sheet.
3. The Velren team and the student each get an email.
4. The team sends the session details, then confirms the place.

Never add student details, passwords or private Sheet links to this repository, because it is public.

## Brand colours

| Colour | Code |
|---|---|
| Electric Blue | `#0057FF` |
| Sunny Yellow | `#FFCE0C` |
| Coral Orange | `#FF6F4A` |
| Bubblegum Pink | `#FF8ABC` |
| Orchid Pink | `#DE6FC9` |
| Vivid Purple | `#8440D6` |
| Deep Navy | `#181D70` |
| Warm Cream | `#FAF6EB` |
| Ink Black | `#0A0A0A` |

## Team

- **Varun Suthar**, co-founder: [LinkedIn](https://www.linkedin.com/in/varun-suthar) · [GitHub](https://github.com/Varun-Suthar-2006)
- **Vighnesh Ramteke**, co-founder: [LinkedIn](https://www.linkedin.com/in/vighnesh-ramteke/)

## Contact

lotusnlithiumofficials@gmail.com

---

© 2026 Velren. All rights reserved. The Velren name, logo and artwork may not be reused without permission.
