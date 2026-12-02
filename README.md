# ACS-3909 course server

A small Node.js and Express server that responds to `GET /` with an HTML page. The page title is **Course Server**, and the heading reads **Hello from Emmanuel's server!**

## Run locally

From the repository root, use Node.js 18 or later and npm:

```sh
npm ci
npm start
```

Open [localhost:3000](http://localhost:3000/) to see the page. The terminal prints the port when the server starts. Press Ctrl+C to stop it.

## How the request is handled

[server.js](./server.js) defines the root route and sends its HTML directly in the response. The server listens on all network interfaces and uses the `PORT` environment variable when set, with 3000 as the default.
