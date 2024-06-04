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
3. `git clone` the repository,
4. Open PowerShell and `cd` to the TSH directory that has `package.json`/`poetry.lock` etc.
5. Run the following commands: (Only needing to do them _once_!)
    1. `npm install` to install all React and JavaScript dependencies
    2. `npm run setup:win` to create a Python virtual environment and install all Python dependencies (and should this fail, check that Python is in your PATH e.g. `echo $env:PATH`)
6. `npm run dev:win` to launch the server. This will also load React with HMR (hot module reloading) so that changes made live will appear in the browser.

## macOS

1. Download [Node.js](https://nodejs.org/). There are two approaches with this:
    1. The easiest method is through [Homebrew](https://brew.sh/) and running `brew install nodejs`
    2. The other way is through the Node.js installer, but this doesn't keep Node up to date!
2. Download [Python](https://www.python.org/downloads/macos/).
    1. If you installed Homebrew from above, this can also be set up with `brew install python`
3. `git clone` the repository,
4. Open Terminal and `cd` to the TSH directory that has `package.json`/`poetry.lock` etc.
5. Run the following commands: (Only needing to do them _once_!)
    1. `npm install` to install all React and JavaScript dependencies
    2. `npm run setup` to create a Python virtual environment and install all Python dependencies (and should this fail, check that Python is in your PATH e.g. `echo $PATH`)
6. `npm run dev` to launch the server. This will also load React with HMR (hot module reloading) so that changes made live will appear in the browser.

## Linux

1. Download Node.js via the [distribution package manager](https://nodejs.org/en/download/package-manager/all),
2. Download `python3` via your distribution's package manager.
3. `git clone` the repository,
4. Open Terminal and `cd` to the TSH directory that has `package.json`/`poetry.lock` etc.
5. Run the following commands: (Only needing to do them _once_!)
    1. `npm install` to install all React and JavaScript dependencies
    2. `npm run setup` to create a Python virtual environment and install all Python dependencies (and should this fail, check that Python is in your PATH e.g. `echo $PATH`)
6. `npm run dev` to launch the server. This will also load React with HMR (hot module reloading) so that changes made live will appear in the browser.

## After installation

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