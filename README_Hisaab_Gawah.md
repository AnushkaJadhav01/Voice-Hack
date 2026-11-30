# Hisaab Gawah (हिसाब गवाह)

### A spoken witness for every wage promise

Hisaab Gawah is a voice-first wage-recording prototype for migrant and
other daily-wage workers in India. It helps a worker record the wage
terms agreed with a contractor, keep a simple attendance and payment
history, and check the amount still due --- without filling out forms or
creating an account.

The idea is simple: **if a wage agreement is spoken, give both sides a
chance to hear it back and acknowledge the same record.**

> **Important:** Hisaab Gawah creates a personal record to help a worker
> explain or support a complaint. It is not a legally certified
> document, a digital signature, or proof that a payment was made.

------------------------------------------------------------------------

## The problem

Daily-wage arrangements are often agreed verbally. A worker may have no
written record of the daily rate, advance, days worked, or payments
received. When the final amount is disputed, the worker can be left
relying on memory while the contractor keeps the written account.

This is especially difficult for workers who are more comfortable
speaking than reading or typing.

## What the prototype does

-   **Record wage terms by voice:** capture a daily wage and an advance
    (peshgi).
-   **Read the terms back:** the worker can hear the interpreted figures
    and confirm or reject them before saving.
-   **Offer contractor acknowledgement:** the phone can be handed to the
    contractor to hear the same terms and respond.
-   **Track attendance:** record one workday per calendar date.
-   **Record payments:** add amounts received, with a confirmation step.
-   **Calculate the balance:** show and speak the running amount due.
-   **Share a record summary:** prepare a text summary that can be
    shared using the device's share options or WhatsApp.
-   **Provide a demo mode:** try sample commands and load an example
    record without using the microphone.

The interface includes Hindi, Marathi, and English speech-recognition
language choices. The current number-word parser is focused on common
Hindi wage and number phrases in Roman script and Devanagari;
recognition and parsing may vary with accent, dialect, and phrasing.

## How it works

1.  The worker speaks the wage and advance.

2.  The browser's speech-recognition feature converts speech into text.

3.  The app parses the wage and advance using JavaScript.

4.  The app reads the interpreted terms back. The worker confirms before
    the record is saved.

5.  The contractor can be invited to acknowledge the terms on the same
    device.

6.  The worker records attendance and payments over time.

7.  The app calculates the balance using straightforward arithmetic:

    `Balance due = (days worked × daily wage) − advance − payments received`

**Money calculations are performed by ordinary JavaScript, not by an AI
model.** The read-back and confirmation steps are intended to help catch
recognition or parsing mistakes.

## Run locally with Docker

### Requirements

-   Docker installed and running
-   Docker Compose (included with current Docker Desktop installations)
-   A modern browser; Chrome or Edge is recommended for speech
    recognition

### Start the app

Clone your public repository and enter the project directory:

``` bash
git clone <your-public-github-repository-url>
cd <repository-directory>
```

Build and start the container:

``` bash
docker compose up --build
```

Open:

``` text
http://localhost:8080
```

The Docker setup uses the official lightweight `nginx:alpine` image to
serve `index.html`.

To stop the app, press `Ctrl+C` in the terminal. If it was started in
detached mode, use:

``` bash
docker compose down
```

### Change the port (optional)

The Compose file maps the host port from the `PORT` environment
variable, defaulting to `8080`.

Linux/macOS:

``` bash
PORT=3000 docker compose up --build
```

PowerShell:

``` powershell
$env:PORT=3000
docker compose up --build
```

Then open `http://localhost:3000`.

No `.env` file, API key, database, or external backend is required to
start the prototype. The included `.env.example` documents the optional
port setting.

## Try it in about a minute

1.  Open the app in Chrome or Edge.

2.  Select the speech language from the menu.

3.  Tap the microphone and say something similar to:

    > "Aaj se Pune site par Ramesh thekedar ke saath kaam shuru. Saat
    > sau dihadi, do hazaar peshgi."

4.  Check the read-back and say **"haan"** if the figures are correct.
    Reject it if they are not.

5.  Use **"Thekedar ki pushti"** to let the contractor hear the terms
    and acknowledge them.

6.  Record attendance with **"Aaj kaam par tha"**.

7.  Ask **"Mera kitna baaki hai?"** to hear the current balance.

8.  Record a payment by saying, for example, **"Aaj 1000 mile"**, and
    confirm the amount.

### Try without a microphone

Turn on **Demo** in the app header. The sample command buttons become
available, including an example record with 22 days of attendance. Demo
mode is useful for exploring the interface when speech recognition is
unavailable.

## Technology

  -----------------------------------------------------------------------
  Part                                Implementation
  ----------------------------------- -----------------------------------
  User interface                      HTML and CSS

  Application logic                   Vanilla JavaScript

  Speech recognition                  Browser Web Speech API
                                      (`SpeechRecognition` /
                                      `webkitSpeechRecognition`)

  Spoken read-back                    Browser Speech Synthesis API

  Language choices                    Hindi (`hi-IN`), Marathi (`mr-IN`),
                                      English (`en-IN`)

  Number parsing                      JavaScript rules for common Hindi
                                      number words

  Local persistence                   Browser `localStorage`

  Web server / container              Nginx on Alpine Linux, Docker
                                      Compose
  -----------------------------------------------------------------------

## Data, privacy and limitations

-   **Local storage:** the record is saved in the browser's
    `localStorage` on the device being used. There is no account or
    cloud database in this prototype.
-   **Device-specific:** records do not automatically sync to another
    phone or browser. Clearing browser data or site storage may erase
    them.
-   **Speech recognition:** speech recognition is provided by the
    browser. It may require an internet connection and microphone
    permission, and availability or accuracy depends on the browser,
    device, language, and accent.
-   **Shared-device risk:** anyone with access to the same browser
    profile may be able to access the locally stored record. Use a
    trusted device and avoid leaving sensitive records open.
-   **Contractor acknowledgement:** this is an acknowledgement flow on
    the same device. The prototype does not independently verify the
    contractor's identity or create a cryptographic signature.
-   **No payment verification:** payment entries are recorded by the
    user; the app does not connect to a bank, UPI provider, or payroll
    system.
-   **Not legal proof:** the generated summary is an aid for
    record-keeping and discussion, not a guarantee of admissibility or
    legal validity.

For these reasons, users should review every amount carefully before
confirming or sharing a record.

## Current scope and future work

This is an early working prototype. Possible next steps include:

-   Testing speech recognition and number parsing with workers across
    more dialects and regions.
-   Adding stronger offline speech support using open Indic speech
    models.
-   Supporting WhatsApp voice-note entry and IVR for basic phones.
-   Adding a secure, consent-based way to share records with trusted
    worker organisations.
-   Exploring offline-first backup and sync while keeping workers in
    control of their data.
-   Improving Marathi and Bhojpuri-friendly Hindi support.

These are planned improvements, not features currently delivered by this
prototype.

## Repository structure

``` text
.
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── index.html
└── README.md
```

## Contributing and feedback

Feedback is welcome, especially from people familiar with migrant-worker
support, labour rights, accessibility, and Indic-language speech
technology.

When reporting an issue, include: - The browser and device used - The
selected speech language - The phrase spoken (avoid sharing personal or
sensitive information) - What the app understood and what you expected

Please do not post workers' personal wage records, phone numbers, or
other private information in public issues.

## Project

**Hisaab Gawah --- Wage Witness**\
Built by **Anushka Jadhav** for **Build for Bharat, Round 2**.\
Theme: **Livelihoods and small business**.
