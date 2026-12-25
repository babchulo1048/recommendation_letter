# Recommendation Letter Helper

A one-page web app that helps university lecturers write a recommendation letter for a student.

**Live:** _(add URL after deploying)_

## How to use
1. Fill the form (your details, the student, how you know them, strengths).
2. Edit the letter preview directly if you wish.
3. Click **Print / Save as PDF** (one A4 page), or **Download Word (.doc)** to paste into your letterhead.
4. Sign and stamp.
5. Scan and send to the student.

Please write only what you have personally observed.

## Presets (personal links)
Each lecturer gets a link that prefills their name, department and course.
They only need to add their email and phone (Mr. Moke also adds his surname).

| Lecturer | Link |
|---|---|
| Mr. Roba Bareto Gada | `<LIVE_URL>/?r=roba` |
| Mr. Moke | `<LIVE_URL>/?r=moke` |
| Mr. Kassawmar Mandefro | `<LIVE_URL>/?r=kassawmar` |
| Mr. Senbeto Kayimo | `<LIVE_URL>/?r=senbeto` |
| Dr. Kassu Tsegaye | `<LIVE_URL>/?r=kassu` |
| Dr. Ashenafi Guye Dumara | `<LIVE_URL>/?r=ashenafi` |

Links also work as `/index.html?r=name`, and names are not case-sensitive. An unknown name shows an empty form.
Without `?r=` the form starts empty (only the student details are filled), so anyone can use it.
Presets contain no phone numbers or emails. Add or change presets in the `PRESETS` object in `index.html`.

## Privacy
Everything stays in your browser (saved in `localStorage`). Nothing is sent anywhere. Use **Clear everything** to remove it.

## Running locally
Just open `index.html` in a browser. No build, no server, works offline.
