# Dhyan: therapy and learning games for children

Dhyan is a web app of therapy and learning games for children with developmental needs, with a therapist-facing side for following their progress. It was built as a final year project.

## What is in it

- **Games:** matching, memory, shapes, colours, animal sounds, problem solving, story and scene description, and emotion games.
- **Camera-based games:** two games read facial expressions with [face-api.js](https://github.com/justadudewhohacks/face-api.js); one also tracks hand gestures with MediaPipe Hands. Camera frames are processed in the browser.
- **Voice and AI features:** a voice assistant (Aura) and content generation run through the Django backend using Groq's API, with English and Urdu responses.
- **Progress:** sessions, rewards (a sticker book and daily missions) and progress charts.
- **Backend:** accounts and roles, patient records, consent and audit logging.

## Stack

React 19, Vite, Framer Motion, Recharts on the front end. Django 5, Django REST Framework, JWT and PostgreSQL (SQLite for local use) on the back end.

## Run it locally

You need Python 3.11 or 3.12 and Node.js 20 or newer. A Groq API key is needed for the voice and AI features.

```bash
git clone https://github.com/MALIKABDULLAHAWAN/FYP.git
cd FYP/Backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export USE_SQLITE=1 DJANGO_DEBUG=1
export GROQ_API_KEY=your-key
python manage.py migrate
python manage.py seed_roles
python manage.py seed_scenarios
python manage.py runserver
```

In a second terminal:

```bash
cd FYP/frontend
npm ci
npm run dev
```

`docker-compose.yml` and [DEVOPS.md](DEVOPS.md) cover the container setup.

## Tests

`npm test` in `frontend/` runs the Jest suite. It is not fully passing yet.

## Privacy

Face and hand analysis happens on the device. Voice and text sent to the assistant go to Groq's API. This is a student project and has not been assessed for HIPAA or other clinical compliance.

## Author

[Malik Abdullah Awan](https://github.com/MALIKABDULLAHAWAN)
