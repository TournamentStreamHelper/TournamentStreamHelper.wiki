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

# Backend / FastAPI

## Adding a Route / Event

To contribute on the backend side, you'll need to read up on [asyncio](https://docs.python.org/3/library/asyncio.html) and how [FastAPI uses it](https://fastapi.tiangolo.com/async/) as well as how [FastAPI works in general](https://fastapi.tiangolo.com/tutorial/). Communication to and from the backend also relies on Socket.io events, particularly python-socketio, but lots of the bootstrapping is a already done.

Adding a route / Socket.io event is done in the `server/api` folder, and TSH uses API versioning in case of major breaking changes to the application but wanting to maintain functionality for existing use cases. To simplify things, functionality is also divided into several files, and it's normally preferred to do it that way. [server/api/__init__.py](https://github.com/TournamentStreamHelper/TournamentStreamHelper/blob/main/server/api/__init__.py) defines the `/api/v1/*` router, and endpoints are placed in the `server/api/v1` folder.

To add a route and event, create a file in `server/api/v1` e.g. `my_thing.py` and import the necessary modules:

```
from server.utils.router import method
from fastapi import APIRouter
from fastapi.responses import ORJSONResponse
```

To have our `__init__.py` see `my_thing.py`, it needs to get a router from the file. This only needs to be declared once in the file, but you'll need to do this for all files in `server/api/v1`. In the next line, an APIRouter should be declared:

```
router = APIRouter()
```

An example of an endpoint being added is below. This will add a POST endpoint to `/api/v1/my_thing`, with the version being `1` from the `/v[number]` part. The Socket.io event ID for the frontend will be `v1.my_thing`, and with it being the "newest" endpoint, it'll alias itself to `my_thing` as well.

```
@method(
    router.post, "/my_thing",
    version="1",
    id="my_thing",
    response_class=ORJSONResponse
)
async def my_thing(name: str) -> ORJSONResponse:
    return ORJSONResponse({"result": f"Hello {name}!"})
```

As we see in the function, it'll take the `name` string and return it as an ORJSONResponse, which is a fast JSON encoder.

The final step to adding the endpoint and event is to grab the `router` from the file and add it to `server/api/__init__.py`:

```
# [...other imports here...]
from server.api.v1 import my_thing

router_v1 = APIRouter(
	prefix="/api/v1",
	tags=["api","api_v1"]
)

# [...other routers defined here...]
router_v1.include_router(my_thing.router)
```

And done! You can go to the `/docs` endpoint to see the OpenAPI spec for it when the server launches.

## HTTP Requests

Use [httpx](https://www.python-httpx.org/async/) with AsyncIO to do network requests. One example to fetch a request is:

```
import httpx

async def fetch_example():
    async with httpx.AsyncClient() as client:
        response = await client.get('https://www.example.com/')
        print(response)
```

## Logging

Please add logging to your functionality! TSH uses [loguru](https://github.com/Delgan/loguru) for logging and can be included by doing:

```
# [...other imports here...]
from loguru import logger

# [...code...]
logger.info("Hello!")
```

For more information on loguru, [see the documentation for it](https://loguru.readthedocs.io/en/stable/overview.html).

# Frontend

The frontend side uses [React](https://react.dev/learn) as well as [Material UI](https://mui.com/material-ui/all-components/) with capability for theming colours.

## Adding a New Route

Different tabs and navigation pages will be in use by [React Router](https://reactrouter.com/en/main/start/tutorial#the-root-route), which is defined in [src/components/router.jsx](https://github.com/TournamentStreamHelper/TournamentStreamHelper/blob/main/src/components/router.jsx).

The first step will be to define a route inside `src/routes`, e.g. `my_thing.jsx`:

```
export default function MyThing() {
    return (
        <p>Hello!</p>
    );
}
```

In `src/components/router.jsx`, we import our MyThing component and define it as a route:

```
// [...all the imports here...]
import MyThing from '../routes/my_thing.jsx';

export const router = createBrowserRouter([
  // [...all of the logic for defining routes are here, add a new object to the array below...]
  {
    path: "/my_thing",
    element: <MyThing />,
    ]
  }
]);
```

Now, if we navigated to `/my_thing` when heading to the TSH frontend, we'll be able to see the `MyThing` component render.

In addition to adding a route, it is possible to add child routes to the main route, handle loading, and much more on the [tutorial pages of react-router](https://reactrouter.com/en/main/start/tutorial#nested-routes).

## Socket.io and the Backend

Since TSH has a Socket.io instance running as a React Context, there's no need to open connections or disconnections, and you can grab the instance at any time. To avoid constant re-renders every time an event is sent or received, React's `useEffect` is necessary whenever defining event handlers. The Socket.io context lives at [src/context/socket.jsx](https://github.com/TournamentStreamHelper/TournamentStreamHelper/blob/main/src/context/socket.jsx).

There's two options you can use:

```
// [...imports and such...]
import { useSocket } from '../context/socket';

export default function MyThing() {
    const [name, setName] = useState("");
    const socket = useSocket();

    const handleSettingName = ({ result }) => {
        setName(result);
    }

    const handleEmit = (name) => {
        // Send the 'v1.my_thing' event to the backend and get the JSON
        socket.emit('v1.my_thing', 'Alice');
    }

    useEffect(() => {
        // Component is mounted - define functions beforehand
        socket.on('my_thing', handleSettingName);

        // Go send to the backend that we want the name

        return () => {
            // Component is unmounted - required!
            socket.off('my_thing', handleSettingName);
        }
    }, [handleSettingName]);

    return (
        name == '' ?
            <button onClick={handleEmit}>Say Hello to Alice</button> : 
            <p>name</p>
    );
}
```

...or:

```
// [...imports and such...]
import { useSocket, useSocketSubscribe } from '../context/socket';

export default function MyThing() {
    const [name, setName] = useState("");
    const socket = useSocket();

    const handleSettingName = ({ result }) => {
        setName(result);
    }

    const handleEmit = (name) => {
        // Send the 'v1.my_thing' event to the backend and get the JSON
        socket.emit('v1.my_thing', 'Alice');
    }

    useSocketSubscribe('my_thing', handleSettingName);

    return (
        name == '' ?
            <button onClick={handleEmit}>Say Hello to Alice</button> : 
            <p>name</p>
    );
}
```

## i18n / Translations

Translating strings is handled in the [src/lang](https://github.com/TournamentStreamHelper/TournamentStreamHelper/tree/main/src/lang) directory. See the [Format.JS](https://formatjs.io/docs/react-intl/components/) documents as to how to use `react-intl`.