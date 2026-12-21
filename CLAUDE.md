# Recommendation Letter Helper

A simple, single-page web app. University lecturers use it to write a recommendation letter for a student:
fill a short form → live letter preview → edit freely → print / save as PDF (or Word) → sign & stamp → scan → send to the student.
Reusable for **any** student, not only Eyoel.

## Keep it lightweight (most important rule)
- **One self-contained `index.html`** (HTML + CSS + vanilla JS inline). No framework, no build step, no npm, no backend, no database, no login, no external APIs, no CDN fonts or libraries.
- Must work **offline** (opened straight from disk) and as a **static site**.
- Fonts: system font stacks only (serif for the letter, e.g. `Georgia, "Times New Roman", serif`; sans for the UI).
- Target: a single file of a few hundred lines that loads instantly on a slow phone connection.

## Project files
```
index.html     ← the whole app
README.md      ← what it is, how to use, live URL
vercel.json    ← optional, only if needed (static site needs nothing)
.gitignore
```

## Features (spec)

### Privacy & storage
- Note at the top: **"Everything stays in your browser. Nothing is sent anywhere."**
- Save the form (and the edited letter) in `localStorage`. **Wrap every read/write in try/catch.**
- **"Clear everything"** button (with a confirm).

### Form (left side; on top on mobile)
- **Referee:** full name, academic title (Dr./Mr./Ms./Prof.), position, department, university, email, phone, date (default today).
- **Student:** full name, pronoun (he/she/they), degree, university, graduation year, CGPA and scale, honours (e.g. "with distinction").
- **Relationship:** course(s) taught, academic year/semester, grade (optional), how long they have known the student.
- **Strengths:** checkboxes: programming, problem solving, mathematics, hard work, reliability, teamwork, communication, independent learning, curiosity. Plus a free-text box "Something specific you observed (optional)".
- **Recommendation level:** strongly recommend / highly recommend / recommend.
- **Addressee:** default "To the Selection Committee" (editable).

### Defaults (all editable)
Student: **Eyoel Demis Tademu**, he, **BSc Computer Science**, **Hawassa University**, **2024**, CGPA **3.62 / 4.0**, **with distinction**.

### Letter (right side): A4-style live preview
- Date, addressee, subject line: "Letter of Recommendation for <student>".
- 4–5 short paragraphs built from the form:
  1. Introduction + the student's degree / CGPA / honours.
  2. How the referee knows the student (course, semester, grade, duration).
  3. Strengths observed + the specific example.
  4. Recommendation for a master's programme and scholarship (uses the level).
  5. Offer to be contacted (email/phone).
- Closing: "Sincerely,", signature line, then name, title, position, department, university.
- Simple, formal English. **No exaggerated praise.** **Leave out any sentence whose field is empty.**
- Pronouns must be correct everywhere (he/his, she/her, they/their + verb agreement: "they are").
- Letter body is **editable** (textarea or contenteditable). After the referee edits it, **stop auto-overwriting** and show a **"Rebuild from form"** button (confirm before overwriting their edits).
- Option checkbox: **"Leave space at top for printed letterhead"** (adds a top margin).
- Small **"Place stamp here"** guide on screen only (hidden when printing).

### Buttons
- **Print / Save as PDF:** `window.print()` with print CSS that prints **only the letter**, A4, clean margins, **one page**.
- **Download Word (.doc):** the letter as an HTML-based `.doc` file (`application/msword`), so they can paste it into their letterhead.
- **Copy text:** copy the plain letter text to the clipboard (with a fallback if the Clipboard API is unavailable).

### Help box
"1) Fill the form  2) Edit the letter as you wish  3) Print or save as PDF  4) Sign and stamp  5) Scan and send to the student."
Plus: **"Please write only what you have personally observed."**

### Design
Clean and professional, neutral colours, serif font for the letter. Mobile-friendly (lecturers may use a phone).

## Testing checklist (do before calling it done)
- [ ] Opens from disk with no network (`file://`).
- [ ] Refresh keeps the form; "Clear everything" resets to defaults.
- [ ] Empty fields drop their sentences cleanly (no "with a CGPA of /" leftovers).
- [ ] he / she / they all read correctly.
- [ ] Edit letter → form changes no longer overwrite → "Rebuild from form" works.
- [ ] Print preview: **one A4 page**, no form, no buttons, no stamp guide. Check with letterhead space on too.
- [ ] .doc opens in Word / LibreOffice with formatting.
- [ ] Copy text works.
- [ ] Looks good at phone width (~375px).
- Tip: headless Chrome can check print output: `google-chrome --headless --print-to-pdf=/tmp/test.pdf --no-pdf-header-footer file://$PWD/index.html` (then check page count).

## Deploy plan (do only when Eyoel asks)
1. `git init`, commit, create a **public GitHub repo** (`gh repo create recommendation-letter-helper --public --source=. --push`).
2. **Vercel:** import the GitHub repo at vercel.com/new. Framework preset **Other**, no build command, output directory = root. Every push to `main` redeploys automatically.
   - Or CLI: `npx vercel` then `npx vercel --prod`.
3. Put the live URL in `README.md`.
- Ask before pushing or deploying. Don't commit secrets (there shouldn't be any).

## About the user
Eyoel is a backend developer. He will share the link with his lecturers so they can write his recommendation letters for master's / scholarship applications. Keep explanations short and clear.
