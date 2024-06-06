# Getting Started

The TSH rewrite requires Node.js (for NPM) for compiling the React frontend using Vite, and Python 3 for the FastAPI server.

## Windows

1. Download [Node.js](https://nodejs.org/). There are two approaches with this:
    1. The easiest method is through [Chocolatey](https://chocolatey.org/install) and running `choco install nodejs`
    2. The other way is through the Node.js installer, but this doesn't keep Node up to date!
2. Download [Python](https://www.python.org/downloads/windows/).
    1. If you installed Chocolatey from above, this can also be set up with `choco install python`
    2. The Python installer from the link above can also accomplish this.
    3. Python can also be installed through the Windows Store.
3. `git clone [url]` the repository
    1. If you're confused, the URL to clone should be on the [repository homepage](https://github.com/TournamentStreamHelper/TournamentStreamHelper) -> green "Code" button.
4. Open PowerShell and `cd` to the TSH directory that has `package.json`/`poetry.lock` etc.
5. Run `npm run setup:win` to install JS dependencies, create a Python virtual environment, and install all Python dependencies.
    1. Should this fail, check that Python is in your PATH e.g. `echo $env:PATH`
    2. You only need to run this command once on `git clone`!
6. `npm run dev:win` to launch the server. This will also load React with HMR (hot module reloading) so that changes made live will appear in the browser.

## macOS / Linux

1. Download Git, Node.js and [Python](https://www.python.org/downloads/macos/).
    1. macOS:
        1. Get [Homebrew](https://brew.sh/),
        2. Run `brew install git node python` to get Git, Node.js, and Python all at once.
    2. Linux:
        1. Get Node via the [distribution package manager](https://nodejs.org/en/download/package-manager/all),
        2. Packages such as `git` and `python3` can also be installed by your distribution's package manager (e.g. `apt` for Debian/Ubuntu)
2. `git clone [url]` the repository
    1. If you're confused, the URL to clone should be on the [repository homepage](https://github.com/TournamentStreamHelper/TournamentStreamHelper) -> green "Code" button.
3. Open Terminal and `cd` to the TSH directory that has `package.json`/`poetry.lock` etc.
4. Run `npm run setup` to install JS dependencies, create a Python virtual environment, and install all Python dependencies.
    1. Should this fail, check that Python is in your PATH e.g. `echo $PATH`
    2. You only need to run this command once on `git clone`!
5. `npm run dev` to launch the server. This will also load React with HMR (hot module reloading) so that changes made live will appear in the browser.

## After installation

- `npm run dev` (`npm run dev:win` on Windows) to run the developer environment with hot-module reloading.
- `npm run server` (`npm run server:win` on Windows) to run the server only and _not_ compile the React frontend.
- `npm run build` to compile the frontend for use by FastAPI. If you get a "missing ./dist/assets" error when launching the server, run this.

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