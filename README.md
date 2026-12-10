# pi-jail

`pi-jail` runs the [Pi coding agent](https://github.com/badlogic/pi-mono) in a rootless Docker container from your current directory. Node.js, bundled tools, and optional runtimes (`mise`, Ruby) are installed in the image, not on your host. A new jail automatically joins the networks of running Docker Compose services for that directory.

**The jail has full access to the selected rootless Docker daemon.** Compose network discovery is a convenience, not an access restriction. Use pi-jail for a trusted development workflow, not to run untrusted code.

## Quick start

You need Bash and a local rootless Docker daemon reachable over a Unix socket. The Docker Compose plugin on the host is optional unless you use the Compose examples.

```bash
install -Dm755 pi-jail "$HOME/.local/bin/pi-jail"
```

Make sure `~/.local/bin` is on your `PATH`, then run from your project directory:

```bash
cd /path/to/project
pi-jail
```

The first run builds the base image (`pi-jail:base`). Later runs reuse it unless the launcher has changed or you request a rebuild or update. You can also run `./pi-jail` directly from this checkout.

## Rootless Docker setup

If rootless Docker is already installed, select and verify it:

```bash
docker context use rootless
docker info --format '{{join .SecurityOptions ","}}'  # must include name=rootless
```

The launcher selects the endpoint in this order: `DOCKER_CONTEXT`, `DOCKER_HOST`, then the active Docker context. An environment override can take precedence over `docker context use rootless`. The launcher uses the same endpoint to check the daemon, build and run containers, and mount the socket. Remote TCP and SSH endpoints are not supported.

On Ubuntu 24.04 with Docker CE installed from Docker's APT repository, a typical one-time setup is:

```bash
sudo apt-get install -y docker-ce-rootless-extras uidmap dbus-user-session slirp4netns
# Optional: stop and disable the system daemon if you don't need it.
sudo systemctl disable --now docker.service docker.socket
dockerd-rootless-setuptool.sh install
sudo loginctl enable-linger "$USER"
docker context use rootless
```

See Docker's [rootless setup and troubleshooting guide](https://docs.docker.com/engine/security/rootless/) if you need to keep the system daemon running or need help with AppArmor, privileged ports, or cgroup delegation.

## What the jail can access

Pi-jail refuses rootful daemons without exception. It runs as UID/GID `0:0` inside the rootless user namespace, where container root maps to the daemon's host user, not host root. This lets Pi write to bind mounts owned by that user. The launcher also drops all Linux capabilities and sets `no-new-privileges` on the jail container.

The Docker socket is mounted at `/var/run/docker.sock` and the standard Docker CLI is unfiltered. From inside the jail, `docker ps` can list unrelated containers on the same daemon, and Docker commands can manage its containers, images, networks, and volumes. The socket can also give code in the jail access to host files that the daemon's user can access, even if those files weren't mounted into the jail. Dropping capabilities on the jail does not restrict what the daemon can do on its behalf.

These are the launcher’s direct bind mounts, all read-write:

| Host path | Container path | Purpose |
|---|---|---|
| Current working directory | Same path | Project files and initial working directory |
| `~/.pi/agent` | Same path | Pi settings, sessions, extensions, and credentials |
| `~/.npm` | Same path | npm cache |
| `~/oss/minimul-skills` | `~/.pi/agent/skills` | Optional shared skills |
| Selected Docker socket (typically `$XDG_RUNTIME_DIR/docker.sock`) | `/var/run/docker.sock` | Full access to the selected rootless daemon |

If `~/oss/minimul-skills` is missing, the launcher warns and skips that mount. If the source exists and `~/.pi/agent/skills` is a symlink, the launcher moves the symlink to a unique `skills.symlink-backup.*` name before creating the mount point.

## Usage

```text
pi-jail [OPTIONS] [-- ARGS...]

  -e, --env KEY=VAL    Pass an environment variable to a new container (repeatable)
  -n, --network NAME   Attach a new container to an extra Docker network (repeatable)
  -r, --rebuild        Rebuild the image, allowing cached layers
      --no-cache       Rebuild without using Docker cache
      --update-pi      Update Pi and bundled extensions without rebuilding base layers
      --with-mise      Include mise in the image
      --with-ruby      Include Ruby via mise in the image (implies --with-mise)
  -s, --shell          Open Bash in a running workspace jail, or start a new one
  -h, --help           Show help
```

```bash
pi-jail -- -p "Summarize this codebase"   # Arguments after -- go to Pi
pi-jail -e MY_VAR=hello
pi-jail --network my-other-stack_default
pi-jail --shell
pi-jail --update-pi
pi-jail --with-mise
pi-jail --with-ruby
pi-jail --no-cache
```

`--shell` looks for a running jail on the selected daemon with a `com.pi-jail.workspace` label matching the current directory. If it finds one, it opens Bash there before checking the image or setting up mounts and networks. Rebuild, environment, and network options do not change the existing container. If no jail matches, it starts a new one running Bash instead of Pi.

## Image variants, mise, Ruby, and updating Pi

The embedded Dockerfile uses multi-stage builds on top of Node.js LTS (Debian Trixie). The base stage includes the Docker CLI and Compose plugin (not a Docker daemon), `gh`, `git`, `jq`, `vim`, `fd`, `rg`, `shellcheck`, `curl`, and build tools. To add APT packages, edit `CUSTOM_APT_PACKAGES` near the top of `pi-jail`; changing the script triggers a rebuild on the next launch of a new jail.

`mise` and Ruby are opt-in and each lives in its own isolated stage so lower layers are reused across variants:

- Default (no flags): `pi-jail:base` — base tools + Pi only.
- `--with-mise`: `pi-jail:mise` — adds `mise` in an isolated layer on top of `base`.
- `--with-ruby`: `pi-jail:ruby-X.Y.Z` or `pi-jail:ruby-latest` — implies `--with-mise` and adds Ruby on top of `with-mise`.

When `--with-ruby` is passed, pi-jail reads the `Gemfile` in the directory you launch it from without executing it. It recognizes a literal three-part Ruby version, such as `ruby '3.4.8'`, or `ruby file: '.ruby-version'` with an exact `X.Y.Z` in the adjacent file. A `.ruby-version` file on its own is not used. If there is no supported pin, the launcher uses the latest stable Ruby available when the fallback Ruby layer is built. Ruby is installed by `mise` at build time and is already on `PATH` inside the container. `--rebuild` can reuse the cached Ruby layer; use `--no-cache` to refresh `ruby-latest`.

To update Pi and its bundled extensions without rebuilding the base, `mise`, or Ruby layers, pass `--update-pi` (e.g. `pi-jail --update-pi` or `pi-jail --with-ruby --update-pi`). It busts only the final `npm install -g` layer and records the cache-bust token in an image label so subsequent `--rebuild` runs do not revert to an older cached Pi layer.

## Compose networking

Start your Compose project on the same daemon, then launch pi-jail from the project's working directory:

```bash
docker compose up -d
pi-jail
```

When creating a jail, the launcher finds running containers whose `com.docker.compose.project.working_dir` label matches the launch directory and attaches the jail to their networks. This lets Pi reach services by Compose service name, for example `http://web:3000`. Add other networks with `--network NAME`. If no networks are detected or specified, the jail uses Docker's default bridge.

### Smoke test

From this repository, with no existing jail running for this directory, start the test service defined in [`compose.yml`](compose.yml):

```bash
docker compose up -d
./pi-jail --shell
```

Inside the jail:

```bash
curl -fsS http://test-web:8080   # => OK
docker ps                       # Lists all running containers on this daemon
```

Exit the shell and run `docker compose down` on the host. The older [`poc/`](poc/) tests expect the removed Compose-filtering shim and are not current acceptance tests for Docker access.

## Pi configuration

Configure credentials in `~/.pi/agent/auth.json` as described in the [Pi provider docs](https://github.com/badlogic/pi-mono/blob/main/packages/coding-agent/docs/providers.md), or pass provider environment variables with `--env`. The jail can read and modify the mounted Pi configuration, including credentials.

The image includes `@zigai/pi-prompt-history` and `pi-vimmode`. To enable them, add `"npm:@zigai/pi-prompt-history"` and `"npm:pi-vimmode"` to the `packages` array in `~/.pi/agent/settings.json` if they aren't already configured.

## License

MIT
