# Getting Started

It's recommended to install Node.js (for NPM) and Python 3, then run `npm run setup` (`npm run setup:win` on Windows) to install Python dependencies and `npm install` to install JavaScript dependencies.

Other commands:

- `npm run dev` (`npm run dev:win` on Windows) to run the developer environment with hot-module reloading.
- `npm run server` (`npm run server:win` on Windows) to run the server only and _not_ compile the React frontend.
- `npm run build` to compile the frontend for use by FastAPI.

# Dependencies in Use

Python:

- asyncio
- [FastAPI](https://fastapi.tiangolo.com/) for server-side rendering and REST APIs
- [Hypercorn](https://pgjones.gitlab.io/hypercorn/how_to_guides/api_usage.html) as the ASGI server
- [httpx](https://www.python-httpx.org/async/) for asyncio web requests
- [loguru](https://github.com/Delgan/loguru) for logging
- [socketio](https://python-socketio.readthedocs.io/en/stable/server.html#uvicorn-daphne-and-other-asgi-servers) for communication to/from React

React:

- React 18
- [Material UI](https://mui.com/material-ui/all-components/)
- [react-router](https://reactrouter.com/en/main/start/overview)
- [react-intl](https://formatjs.io/docs/react-intl/) for i18n
- [react-use-websocket](https://github.com/robtaussig/react-use-websocket?tab=readme-ov-file#getting-started) for Socket.io support
- [zustand](https://github.com/pmndrs/zustand) for state management

# Roadmap

(To be edited)