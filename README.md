# WebSocket Chat

Real-time group chat built for a network programming course to practice WebSockets. Users pick a name and join a single public room where messages and join/leave notices are broadcast to everyone.

**Category:** Academic · Network programming course project
**Status:** Completed
**Stack:** Java 17 · Spring Boot 3 · Spring WebSocket (STOMP over SockJS) · HTML · CSS · JavaScript

## Features

- STOMP endpoint at `/ws` with SockJS fallback
- Messages sent to `/app/chat.sendMessage` are broadcast to `/topic/public`
- Join and leave notifications (username kept in the WebSocket session)
- Static web client served by the same Spring Boot app

## Getting started

Requirements: JDK 17.

```bash
./mvnw spring-boot:run
```

Then open http://localhost:8080 in two or more browser tabs.

## Credits

Team project. Original repository: [Scurvybelt/ProyectoProgramacionRedes](https://github.com/Scurvybelt/ProyectoProgramacionRedes).

Based on Ali Bouali's Spring Boot WebSocket chat example, licensed under the Apache License 2.0 (see `LICENSE`).
