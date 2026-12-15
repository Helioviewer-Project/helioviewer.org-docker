# Helioviewer Docker
This repo provides a containerized development environment for working with Helioviewer

The php, python and movie-worker images are built and pushed by the api repo from its `docker/` folder (the `build-images` action and the `docker-images.yml` workflow there). Only the node image is built here. `compose.yaml` starts the stack from the published images; the shared `helioviewer-docker` action calls the api action to build them from an api commit that changes them.

# Usage
To run the dev environment, install [Docker](https://docs.docker.com/get-docker/)

Once installed clone this repo and run docker compose:

```bash
git clone --recurse-submodules https://github.com/Helioviewer-Project/helioviewer.org-docker.git
cd helioviewer.org-docker
cp .env.example .env
./manage init
./manage build_js_css # For web client (also installs npm dependencies)
docker compose up -d --wait
./manage init_superset # For apache superset service
```

It may take a while for the containers to be built and the application to start up.
Once the output from docker settles down, check that it's running by going to http://localhost:8080/

## Configuration

Configuration is made via the `.env` file. By default this is set to
bind and run everything on localhost. You can change this by editing `.env`
After modifying .env, you may need to re-run `./manage init` to apply
new env settings. You also may need to restart services via `docker compose up` again.

## Testing a dev version of @helioviewer/sun
By default the web client uses the `@helioviewer/sun` version pinned in
`helioviewer.org/package-lock.json`. To test an unreleased version, run
`./manage install_sun <spec>`, or set `HV_SUN_VERSION` in `.env` or the
environment and run `./manage install_sun` with no argument:

```bash
./manage install_sun pr:123          # Pull request #123 of Helioviewer-Project/sun
./manage install_sun branch:my-fix   # Branch of Helioviewer-Project/sun
./manage install_sun ../sun          # Local checkout
./manage install_sun @helioviewer/sun@0.8.2  # Published npm version
./manage install_sun github:user/sun#ref  # Any other npm spec, verbatim
```

This installs the dev sun and rebuilds the 3D bundle
(`helioviewer.org/resources/js/dist/hv3d.js`); just reload the page.
It is installed with `npm install --no-save`, so the submodule's `package.json`
and `package-lock.json` are not modified. Published npm versions (e.g. `0.8.2`)
work as-is. Git refs and local checkouts are built from source and must be based
on a sun version newer than 0.8.2 (older source doesn't build `dist/` on install
and will be rejected).

Note: `./manage build_js_css` reinstalls npm dependencies and **replaces the
installed sun with the lockfile version**. Run `build_js_css` first and
`install_sun` after it. `./manage up --sun <spec>` (or `preup --sun <spec>`)
does this automatically. To go back to the pinned version, run
`./manage build_js_css`.

In CI, the composite action accepts a `sun-version` input. For example, to run
Helioviewer's tests against a sun pull request from sun's own workflow:

```yaml
- uses: actions/checkout@v4
  with: { path: sun }
- uses: Helioviewer-Project/helioviewer.org-docker/.github/actions/helioviewer-docker@main
  with:
    sun-version: ${{ github.workspace }}/sun
```

# Testing
For contributors to this environment, you can write tests to verify that the
Helioviewer environment is working. The `tests` folder contains scripts that
test a particular feature of Helioviewer.

After creating a test, add it to the `Test Helioviewer environment` step in
`.github/workflows/build-check.yaml


## Debugging
The container has xdebug configured for debugging.
If you have xdebug listening on port 9003 (the default xdebug port), then php code running in the container will trigger debug requests.

Client configuration may vary.

### VSCode
For vscode, install the PHP Debug extension provided by xdebug and use the following configuration:
```json
{
    "name": "Listen for Xdebug",
    "type": "php",
    "request": "launch",
    "port": 9003,
    "pathMappings": {
        "/var/www/api.helioviewer.org": "${workspaceFolder}"
    }
}
```

The php containers use a production php.ini by default. If you wish to enable debug php for development, set the environment variable ENV=dev

# Troubleshooting
If the helioviewer isn't loading for you, here are the first things to check.

## Submodules
The `helioviewer.org` repository relies on some submodules.
Make sure to run `git submodule update --init --recursive --remote` in the helioviewer.org repository.
If you cloned this repo with `--recurse-submodules` then this likely isn't the problem.

## Bad configuration
On a clean setup, the container installs its own `Config.ini` and `Private.php` in `api/settings`, and `Config.js` in `helioviewer.org/resources/js/Utility`.

Double check these files if you're getting strange errors. Config.js should point to `localhost:8080/8081` and not `*helioviwer.org`.


## Services not running
There are 5 primary containers that make up this environment
- redis
- mariadb
- API server
- Web Server
- Movie Builder

There is also a "CLI" container, which doesn't provide any direct service, but is useful for development purposes like downloading test data or accessing application data.

If any of the primary containers aren't running properly, this could be the source of some issues.

## XDebug Ports
If anything is listening on port 9003 besides xdebug, it can interfere with the xdebug extension running in the container.

The **Jupyter** extensions by microsoft use port 9003 when you are working with a python notebook in vscode.
This will interfere with the xdebug extension in the container, and it will seem like the webserver has hung.

If everything seems like it should be working, but requests are hanging for no apparent reason, check if you have a running process listening on port 9003.
