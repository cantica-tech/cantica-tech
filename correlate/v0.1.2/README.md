# correlate-app 0.1.2

Installers for correlate-app 0.1.2. The Sump it provisions is
`ghcr.io/cantica-tech/correlate-sump:0.1.2`, for amd64 and arm64. Each file's SHA-256 is in
[`manifest.json`](manifest.json).

| System | Architecture | Installer | Size |
| ------ | ------------ | --------- | ---- |
| Linux | `x86_64` | [`correlate-app-0.1.2-linux-x86_64.AppImage`](https://github.com/cantica-tech/cantica-tech/releases/download/correlate-v0.1.2/correlate-app-0.1.2-linux-x86_64.AppImage) | 122 MB |
| Windows | `x64` | [`correlate-app-0.1.2-win-x64.exe`](https://github.com/cantica-tech/cantica-tech/releases/download/correlate-v0.1.2/correlate-app-0.1.2-win-x64.exe) | 106 MB |
| macOS | `arm64` | [`correlate-app-0.1.2-mac-arm64.dmg`](https://github.com/cantica-tech/cantica-tech/releases/download/correlate-v0.1.2/correlate-app-0.1.2-mac-arm64.dmg) | 127 MB |
| macOS | `x64` | [`correlate-app-0.1.2-mac-x64.dmg`](https://github.com/cantica-tech/cantica-tech/releases/download/correlate-v0.1.2/correlate-app-0.1.2-mac-x64.dmg) | 130 MB |

The Sump image, saved per architecture, to load where the registry cannot be
reached (`docker load -i <file>`; then the app provisions it as usual):

| System | Architecture | Image | Size |
| ------ | ------------ | ----- | ---- |
| Linux (Docker) | `amd64` | [`correlate-sump-0.1.2-linux-amd64.tar`](https://github.com/cantica-tech/cantica-tech/releases/download/correlate-v0.1.2/correlate-sump-0.1.2-linux-amd64.tar) | 148 MB |
| Linux (Docker) | `arm64` | [`correlate-sump-0.1.2-linux-arm64.tar`](https://github.com/cantica-tech/cantica-tech/releases/download/correlate-v0.1.2/correlate-sump-0.1.2-linux-arm64.tar) | 143 MB |

The installers may be unsigned; the system then asks before opening them.
On macOS, right-click the app and choose Open (or allow it in System
Settings, Privacy & Security). On Windows, choose More info, then Run anyway.
On Linux, make the AppImage executable (`chmod +x`) and run it.

## Install a Sump on a remote host over SSH

correlate-app's **New Sump…** installs a Sump on a Docker host over SSH. With
an image file, it streams the file over SSH into `docker load` on the host and
runs the image the file holds: the host never needs the registry.

```mermaid
flowchart LR
    app["correlate-app<br/>New Sump…"] -- "image file, over SSH" --> load["docker load"]
    subgraph host["Remote host"]
        load --> image["correlate-sump:0.1.2"] --> sump["Sump on 127.0.0.1"]
    end
    sump -. "the app's SSH forward" .-> app
```

1. **Get the image file for the host's architecture.** On the host,
   `uname -m` says which: `x86_64` takes `correlate-sump-0.1.2-linux-amd64.tar`, `aarch64` takes
   `correlate-sump-0.1.2-linux-arm64.tar`. Download it from this release, or join and unzip its pieces
   here (see below). Gzipping it is optional (`gzip correlate-sump-0.1.2-linux-amd64.tar`): `docker load`
   reads `.tar` and `.tar.gz` alike. A file you make yourself must hold
   exactly one named image: `docker save ghcr.io/cantica-tech/correlate-sump:0.1.2 | gzip >
   correlate-sump-0.1.2.tar.gz`, from the image's name, not its ID.

2. **Make the host ready.** The app runs `docker` as the SSH user, without
   `sudo`:

   ```sh
   docker version                  # Docker is running
   docker compose version          # with the Compose plugin
   id -nG | grep -w docker         # the user is in the docker group
   ```

   The user's `~/.ssh/authorized_keys` must hold the key you will use. With
   correlate-app's own key, copy it from the dialog (step 4) and add it
   there first. The app keeps its files in `~/.correlate-sump` on the host.

3. **Open New Sump…** in the Sump section of the app's sidebar.

4. **Fill in the dialog**, then press **Connect**:
   - *SSH username*, *Remote SSH host*, *SSH port*: as for
     `ssh -p 22 deploy@docker-host.example.com`.
   - *SSH private key*: correlate-app's own key, a key file on this machine
     (Browse…), or the key pasted.
   - *Server image*: **Local .tar or .tar.gz file**, then Browse… to the file
     of step 1 (`.tar`, `.tar.gz` or `.tgz`).

5. **Wait.** The app connects over SSH, checks Docker, loads the image file
   (the longest step: the file goes over SSH, for up to 30 minutes), writes
   the compose file, starts the Sump, waits for its health check, makes you
   its owner with the app's own identity key, then opens its SSH forward and
   switches the window to it (asking first if a recording is live). The Sump
   listens only on `127.0.0.1` on the host: no port opens to the network.

6. **If it stops**, the dialog names the step and the reason, and nothing is
   left running on the host:

   | Step | Usual cause | What to do |
   | ---- | ----------- | ---------- |
   | check | The file is not a `.tar`, `.tar.gz` or `.tgz` file, or is gone | Choose it again with Browse… |
   | connect over SSH | The key is not authorized, or the host, port or user is wrong | Try `ssh -p <port> <user>@<host>` with the key |
   | check Docker on the host | Docker is not running, or the user is not in the `docker` group | Run the step 2 checks |
   | load the image file on the host | No named image or several in the file, a damaged file, or a full disk | Save it again by name; `df -h` on the host |
   | start the Sump | No Compose plugin, or the other architecture's image | `docker compose version`; `uname -m` |
   | wait for the Sump | The container started but is not healthy | `docker compose -p correlate-sump logs` on the host |

## The zips in this folder

Each file above, zipped; a zip over 95 MB is cut into numbered pieces
(`.001`, `.002`, ...). Download every piece of one file into one folder,
then open its `.001` with 7-Zip, which joins them; or join them and unzip:
`cat <name>.zip.0* > <name>.zip && unzip <name>.zip` (macOS, Linux), or
`copy /b <name>.zip.001+<name>.zip.002 <name>.zip` (Windows, every piece in
order).

| File | Pieces |
| ---- | ----- |
| `correlate-app-0.1.2-linux-x86_64.AppImage` | [`correlate-app-0.1.2-linux-x86_64.AppImage.zip.001`](correlate-app-0.1.2-linux-x86_64.AppImage.zip.001), [`correlate-app-0.1.2-linux-x86_64.AppImage.zip.002`](correlate-app-0.1.2-linux-x86_64.AppImage.zip.002) |
| `correlate-app-0.1.2-mac-arm64.dmg` | [`correlate-app-0.1.2-mac-arm64.dmg.zip.001`](correlate-app-0.1.2-mac-arm64.dmg.zip.001), [`correlate-app-0.1.2-mac-arm64.dmg.zip.002`](correlate-app-0.1.2-mac-arm64.dmg.zip.002) |
| `correlate-app-0.1.2-mac-x64.dmg` | [`correlate-app-0.1.2-mac-x64.dmg.zip.001`](correlate-app-0.1.2-mac-x64.dmg.zip.001), [`correlate-app-0.1.2-mac-x64.dmg.zip.002`](correlate-app-0.1.2-mac-x64.dmg.zip.002) |
| `correlate-app-0.1.2-win-x64.exe` | [`correlate-app-0.1.2-win-x64.exe.zip.001`](correlate-app-0.1.2-win-x64.exe.zip.001), [`correlate-app-0.1.2-win-x64.exe.zip.002`](correlate-app-0.1.2-win-x64.exe.zip.002) |
| `correlate-sump-0.1.2-linux-amd64.tar` | [`correlate-sump-0.1.2-linux-amd64.tar.zip.001`](correlate-sump-0.1.2-linux-amd64.tar.zip.001), [`correlate-sump-0.1.2-linux-amd64.tar.zip.002`](correlate-sump-0.1.2-linux-amd64.tar.zip.002) |
| `correlate-sump-0.1.2-linux-arm64.tar` | [`correlate-sump-0.1.2-linux-arm64.tar.zip.001`](correlate-sump-0.1.2-linux-arm64.tar.zip.001), [`correlate-sump-0.1.2-linux-arm64.tar.zip.002`](correlate-sump-0.1.2-linux-arm64.tar.zip.002) |
