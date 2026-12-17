# Dynamic Energy Control System (DECS)

Computer Engineering senior design project at the University of Kansas, Jayhawk Engineering Design Laboratory.

DECS is a smart outlet prototype designed to reduce unnecessary standby power consumption. This repository contains the web application and backend software for its central control hub.

## My contribution

**Fahad Almarri — Lead Software Engineer**

- Developed the Python and Flask backend for the Raspberry Pi Compute Module 5 (CM5).
- Built a web dashboard with password-based login, outlet control, device status and heartbeat feedback.
- Implemented HTTP endpoints and MQTT communication with embedded devices.
- Participated in system integration, troubleshooting and prototype testing.

## Project documentation

- [Final project poster](docs/Final%20Poster.pdf)
- [Final presentation and demonstration](docs/Final%20Presentation.pdf)

## System architecture

The web dashboard communicates with the Flask backend over HTTP. The backend uses MQTT to send commands to the Raspberry Pi Pico 2 W and receive device status and heartbeat updates.

`Web dashboard ↔ Flask (CM5) ↔ MQTT broker ↔ Pico 2 W ↔ Outlet relay`

## Technologies

Python, Flask, HTML, CSS, JavaScript, MQTT, Raspberry Pi CM5 and Pico 2 W.

## Repository contents

- `server.py`: Flask routes, authentication, device state and MQTT integration.
- `templates/`: login page and outlet control dashboard.
- `Static/`: project logo.
- `requirements.txt`: Python dependencies.
- `docs/`: final project poster and presentation.

## Prototype setup

Install the Python dependencies and run the server:

```bash
python -m pip install -r requirements.txt
python server.py
```

Open `http://localhost:5000` on the development machine. Configure the login password and session secret before use. MQTT is disabled by default and requires broker configuration for hardware integration.

This repository preserves an earlier software snapshot with one outlet. It is a development prototype, not a production deployment. The final presentation documents successful backend, dashboard and MQTT integration, including a low-voltage LED control demonstration, and identifies remaining PCB integration and stress testing.

## Project team

- Kieran Egan — Project Lead and Embedded Systems Engineer ([embedded software](https://github.com/Kieran-Egan/DECS-Embedded-Software)).
- Zachary Schneider — Lead Hardware Engineer.
- Fahad Almarri — Lead Software Engineer.
