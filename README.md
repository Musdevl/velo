# 🚲 Vélo


---

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Contributors](#contributors)
- [License](#license)

---

## Overview

**Vélo** is a bike route planning application that integrates JCDecaux bike station data, OpenRouteService for itinerary computation, and a real-time weather feed via ActiveMQ. Users can search for routes on an interactive map and receive live weather updates influencing their trip planning.

The project showcases a heterogeneous architecture mixing a vanilla JS frontend, a C# WCF/SOAP backend, a Java ActiveMQ weather producer, and a proxy/cache layer.

---

## Architecture

```
┌─────────────────────┐
│   Frontend (JS)     │  http://localhost:8080
│   Map + RouteInput  │
│   + Weather Widget  │
└────────┬────────────┘
         │ SOAP / HTTP
         ▼
┌─────────────────────┐       ┌──────────────────┐
│    GPS Server (C#)  │──────▶│  Proxy / Cache   │
│    WCF Service      │       │  (C# WCF)        │
└─────────────────────┘       └────────┬─────────┘
                                       │
                    ┌──────────────────┼──────────────────┐
                    ▼                  ▼                   ▼
             JCDecaux API       OpenRouteService      ActiveMQ
             (bike stations)    (routing engine)   (weather feed)
                                                        ▲
                                               ┌────────┴────────┐
                                               │ WeatherProducer  │
                                               │     (Java/Maven) │
                                               └─────────────────┘
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML / CSS / JavaScript, Leaflet.js |
| GPS Server | C# (.NET Framework), WCF / SOAP |
| Proxy / Cache | C# (.NET Framework), WCF |
| Weather Producer | Java, Maven, ActiveMQ client |
| Message Broker | Apache ActiveMQ 6.1.8 |
| Routing API | OpenRouteService (ORS) |
| Station Data | JCDecaux API |

---

## Prerequisites

- [Apache ActiveMQ 6.1.8](https://activemq.apache.org/) — must be running before launching the app
- Python 3 — to serve the frontend as a static web server
- Maven — to build and run the WeatherProducer
- .NET Framework — to run the C# GPS Server and Proxy (Windows)

---

## Getting Started

### Quick start (Windows — recommended)

Run the following script **as Administrator** — it starts the frontend, the GPS Server, and the WeatherProducer in one go:

```bat
./start.bat
```

Then open your browser at: [http://localhost:8080](http://localhost:8080)

---

### Manual start

> ActiveMQ 6.1.8 must be running at all times.

**1. Frontend**

```bash
cd FrontEnd
python -m http.server 8080
```

**2. GPS Server**

```bash
cd BackEnd/GPS_Server/bin/Debug
./GPS_Server.exe
```

**3. WeatherProducer**

```bash
cd BackEnd/WeatherProducer
mvn clean compile
mvn exec:java
```

---

## Usage

### Weather simulation

Once the WeatherProducer terminal is open, type a number to publish a weather event to ActiveMQ:

| Input | Weather | Effect |
|---|---|---|
| `1` | ☀️ Sun | Good conditions |
| `2` | 🌧️ Cloud | Bad conditions |

The frontend weather widget updates in real time via the ActiveMQ topic.

### Route planning

1. Enter a departure and arrival address in the route input panel
2. The map displays available JCDecaux bike stations along the itinerary
3. The computed route is drawn using OpenRouteService

---

## Project Structure

```
velo/
├── FrontEnd/               # Vanilla JS web app (served via Python HTTP server)
│   ├── index.html
│   ├── main.js
│   ├── style.css
│   ├── components/
│   │   ├── Map/            # Leaflet map + legend
│   │   ├── RouteInput/     # Address autocomplete + route service
│   │   ├── SideBar/        # Side panel UI
│   │   └── WeatherMQ/      # ActiveMQ weather widget
│   └── GPS_Client/         # C# console client (classic & Paris search menus)
├── BackEnd/
│   ├── GPS_Server/         # C# WCF service (routing, JCDecaux, ORS integration)
│   ├── Proxy/              # C# WCF proxy with caching layer
│   └── WeatherProducer/    # Java Maven app publishing weather events to ActiveMQ
├── start.bat               # One-click launcher (run as Administrator)
└── Velo.sln                # Visual Studio solution
```

---

## Contributors

| Name | GitHub |
|---|---|
| Driss | [@MkDriss](https://github.com/MkDriss) |
| Cyril |[@Musdevl](https://github.com/Musdevl) |

---

## License

This project is licensed under the terms of the [LICENSE](./velo/LICENSE) file included in this repository.