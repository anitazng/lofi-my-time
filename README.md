# lofi-my-time
A lofi playlist generator that creates a Spotify playlist on your account sized to the length of your intended study session.

> **Note:** This project was originally deployed on Heroku, but the live demo is no longer hosted.

## How it works
1. Log in with Spotify (OAuth via `django-allauth`).
2. Enter your study session length in minutes.
4. The app samples tracks from a public lofi playlist using the Spotify Web API, selects enough songs to fit your session length, creates a new playlist on your account, and adds the tracks.

To make the most of this application, turn off autoplay in your Spotify settings. Music will then stop at the end of the playlist, marking the end of your study session.

## Tech stack
Python, Django, django-allauth (Spotify OAuth), Spotify Web API, HTML/CSS

## Project structure
- `app/`: Django views for the home, about, and playlist pages
- `lofi_my_time.py`: script that connects to the Spotify Web API and builds the playlist
- `lofi_my_time/`: project settings and URL routing
- `templates/`, `static/`: HTML templates, CSS, and images

