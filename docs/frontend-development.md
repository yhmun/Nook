# Frontend Development

This guide describes setting up a static frontend with Vite and TypeScript.
The frontend source lives in `web/`; Caddy serves the built files from
`/srv/nook/site` on the server.

## Requirements

Install [Node.js](https://nodejs.org/) and npm on the development machine.
Check the [Vite documentation](https://vite.dev/guide/) for supported Node.js
versions.

## Create the frontend

From the Nook repository root, create a Vite project with the vanilla
TypeScript template:

```sh
npm create vite@latest web -- --template vanilla-ts
cd web
npm install
```

Run the development server and open the local URL it prints:

```sh
npm run dev
```

The development server is for local development; it does not need to run on
the production server.

## Build and deploy

From `web/`, build the site:

```sh
npm run build
```

Vite writes the output to `web/dist/`. On the EC2 instance, create the
deployment directory and give `ec2-user` permission to write to it:

```sh
sudo install -d -o ec2-user -g ec2-user -m 755 /srv/nook/site
```

From the Nook repository root on the development machine, copy the build
contents to that directory:

```sh
scp -i ~/.ssh/ec2.pem -r web/dist/* "ec2-user@<EC2_HOST>:/srv/nook/site/"
```

Replace the key path and `<EC2_HOST>` with your SSH key and the instance's
domain or IP address. The wildcard does not include hidden files. The copy
overwrites matching files but does not remove old files; remove outdated build
files as part of deployment. Keep the frontend source in version control so
the site can be rebuilt.

The Compose configuration mounts `/srv/nook/site` read-only at `/srv` in the
Caddy container, and the Caddyfile configures Caddy to serve that directory.
Create the host directory before starting Compose.

## WebAssembly

Compile C/C++ applications to WebAssembly using a toolchain such as
[Emscripten](https://emscripten.org/). Include the resulting files in the
frontend build; for files that should be copied unchanged, Vite's `public/`
directory is one option. The native application may need changes to run in a
browser.
