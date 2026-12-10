# Container runtimes

Match the runtime by `docker context show` first, then by the endpoint from `docker context inspect`. Where a cell says *unverified*, the vendor docs don't state it (checked 2026-12-09). Match on the endpoint pattern, and tell the user what you matched on.

| Runtime | Context name | Endpoint pattern | Start command | Who runs it | Waits until ready? |
|---|---|---|---|---|---|
| OrbStack | `orbstack` | `~/.orbstack/run/docker.sock` | `orbctl start` | agent, on yes | unverified, so follow with `docker info` |
| Docker Desktop, macOS | unverified, often `desktop-linux` | `~/.docker/run/docker.sock` (unverified) | `open -a Docker`, or `docker desktop start` where the plugin exists | agent, on yes | `docker desktop start` waits unless given `--detach`. `open -a` doesn't wait |
| Docker Desktop, Linux | `desktop-linux` | `~/.docker/desktop/docker.sock` | `systemctl --user start docker-desktop` | agent, on yes | unverified |
| Docker Desktop, Windows | unverified | named pipe | `docker desktop start` where the plugin exists, otherwise the Start menu | user | `docker desktop start` waits |
| Colima | unverified, Colima sets itself as the default context | `~/.colima/<profile>/docker.sock` | `colima start` (profile from `COLIMA_PROFILE`) | agent, on yes | unverified |
| Rancher Desktop | unverified | `~/.rd/docker.sock` (unverified) | `rdctl start --wait` | agent, on yes | only with `--wait` |
| Podman | `podman`, if the user created one | `…/podman/machine/podman.sock` | `podman machine start` | agent, on yes | unverified. Errors if already running |
| Linux system daemon | `default` | `/var/run/docker.sock` | `sudo systemctl start docker` | user, since it needs sudo | unverified |
| WSL2 with Docker Desktop | `default` inside the distro | Windows-side engine | start Docker Desktop on Windows | user | — |
| Anything else | — | — | — | user | — |

After any start command, confirm with `docker info` before telling the user to reconnect. A command that returns early leaves the engine still booting.

For a runtime the table doesn't list, report the context name and endpoint, and ask the user how they start it.

Sources: docs.docker.com (desktop CLI, Linux install, daemon start), docs.orbstack.dev, Colima's README and FAQ, the Rancher Desktop `rdctl` reference, docs.podman.io, and podman-desktop.io.
