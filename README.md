# Smart Repairman Assistant

A Flask web app that helps people decide what to do when a car or home appliance breaks. The user describes the problem in plain words, and the app returns how serious it is, what it may cost, what to do next and which technicians can help.

Built in under 24 hours at a Google Build With AI hackathon.

**Stack:** Python · Flask · HTML · CSS · JavaScript

## Demo

Watch [`Hackthondemo.mp4`](Hackthondemo.mp4).

## Features

- **Severity check:** sorts the problem into one of the levels below
- **Cost estimate:** gives a price range based on the machine and the severity
- **Next steps:** suggests simple fixes or safety actions
- **Technician search:** lists matching technicians when professional help is needed

| Level | Example | Advice |
|---|---|---|
| Critical | Smoke, gas leak, brake failure | Stop using the machine now |
| Professional | Transmission, wiring, compressor | Get help within 24 hours |
| Simple | Clogged filter, loose part | Fix it when convenient |
| Unknown | No known symptom found | Ask for an assessment |

## API

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Web page |
| `POST` | `/analyze` | Full analysis. Form fields: `machine_type`, `symptoms`, `location` |
| `GET` | `/api/workers/<machine_type>` | Technicians for a type of machine |
| `GET` | `/api/price-estimate` | Price range. Query fields: `machine_type`, `severity`, `symptoms` |

## Getting started

```bash
git clone https://github.com/Maramallah/smart-repairman-assistant.git
cd smart-repairman-assistant
pip install flask
python try1.py
```

Then open `http://localhost:5000`.

## Current scope

This is a working prototype. Symptoms are matched with keyword rules, and the prices and technicians are sample data. The next steps would be a trained text classifier, real pricing data and a live technician database.
