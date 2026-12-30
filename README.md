# Smart Repairman Assistant

Hackathon project: a Flask web app that reads a user's description of a machine problem and tells them how serious it is and what to do next.

## How it works

- The user types the symptoms and picks the machine type.
- A rule-based NLP analyzer matches the text against keyword lists for three levels:
  - **Critical**: for example smoke, gas leak or brake failure. Stop using the machine.
  - **Needs a professional**: for example transmission, wiring or compressor problems.
  - **Simple fix**: for example a clogged filter or a loose part, with do-it-yourself steps.
- The app returns the result as JSON and shows it on a web page.

## Tech

Python, Flask, regular expressions.

## Files

- `try1.py`: the Flask app.
- `Hackthondemo.mp4`: demo video.
