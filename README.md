# Phishing demo — for education only

> **Warning.** This is a phishing demo. It is kept only to teach students and
> learners **how a phishing attack works**, so they can recognize and avoid one.
> **Do not deploy it. Do not make it public. Do not use it against anyone.**
> Capturing another person's login details is illegal and harmful. The author
> states this is for education purposes and must not be misused.
>
> **This is a highly sensitive private repository.** As a safeguard it is kept
> private so that no one can misuse it, and it is intended for **local
> educational use only** — to study and demonstrate how phishing works. It must
> **never be put live** or hosted on a public server.

## What this is

An old practice project (2021) that imitates a **fake Facebook login page**.
It exists to show, for learning, the shape of a credential-phishing page: a page
that looks like a real sign-in screen but secretly sends whatever the victim
types to the attacker instead of to the real service.

## What phishing is, and what this demo illustrates

Phishing tricks a person into entering real credentials on a page that only
*looks* trustworthy. This demo illustrates the common ingredients of such an
attack, so learners can spot them in the wild:

- A **look-alike login screen** that copies a real brand's logo, styling and text.
- **Hidden data capture**: what the user types is quietly sent somewhere the
  user never sees.
- **Extra silent data grabs** beyond the password — here, the browser's
  geolocation, the date/time, the user-agent, and scaffolding for webcam capture.
- **No real sign-in** ever happens; the only purpose is to harvest the input.

Recognizing these signs — an unexpected login prompt, a URL that is not the real
site, a page asking for camera or location without reason — is the defensive
lesson this demo is meant to support.

## Why you must never run this

Beyond being a phishing tool, the code has serious security problems that make
it dangerous to host at all:

- **Hard-coded database credentials** are committed in the source (and in the
  git history). Any copy exposes them.
- **SQL injection**: user input is concatenated straight into SQL queries.
- Captured passwords would be stored **in plain text**.

## Status

Archived as an educational example only. Highly sensitive and private. Not
maintained, for local study only, never to be deployed live, and must stay
private.
