# CareBridge

A doctor-facing consultation assistant built to reduce clinician burnout. CareBridge turns a doctor–patient consultation into a printable, doctor-signed **Consultation Note**: symptoms, diagnosis, and lists for medicines, exercises, meals and tests, with space for the doctor's signature.

**Live demo:** https://dftsaurin.github.io/carebridge/

> Personal project and prototype. Not a medical device. Do not enter real patient data.

## How it works

- Dictation is captured with the browser's built-in speech-to-text (raw transcript, no cleanup).
- Symptoms found in the transcript are matched against two lookup databases: one linking symptoms to possible conditions, and one linking conditions to medicines, exercises, meals and tests.
- Nothing counts until the doctor reviews and selects it. Every suggestion needs the doctor's consent.
- The final note is printable and signed by the doctor.

## No AI generation yet

CareBridge uses no generative AI and no trained or predictive models. It only correlates transcript symptoms to the two databases using plain, readable rules.
Maybe later I could add generative, analytical and predictive AI for a more autonomous workflow and better, all-round results compared to a hard coded database.

## Run locally

It's a single HTML file. React and Babel load from a CDN, so you need an internet connection.

```bash
git clone https://github.com/dftsaurin/carebridge.git
cd carebridge
python -m http.server 5173
```

Then open http://localhost:5173/. Use `localhost` or HTTPS rather than opening the file directly, because browser dictation usually needs a secure context.

## Tech

React 18 (UMD build via CDN), Babel standalone, plain CSS.

## License

MIT
