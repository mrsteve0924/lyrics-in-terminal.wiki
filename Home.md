# Install from source

This guide uses the wheel-based workflow used by Arch Linux: build with
`python -m build` and install with `python -m installer`. The Python commands
are portable across Linux distributions; dependency package names differ.

Choose one installation method:

- **Portable per-user install:** installs the application in its own virtual
  environment and provides `~/.local/bin/lyrics`.
- **Arch/pacman install:** builds a package in a separate directory and installs
  the pacman-owned executable at `/usr/bin/lyrics`.

The examples use `python3`, which is also provided by Arch's `python` package.
On Arch, `python -m ...` is equivalent. Use the distribution's system Python,
rather than a separately installed Python, so it can load the packaged D-Bus
bindings.

## 1. Install dependencies

Required runtime packages are `dbus-python` (imported as `dbus`) and `requests`,
plus Python's
`curses` support and a running desktop session D-Bus. Build/install tools are
`build`, `installer`, `setuptools`, and `wheel`. Install Git as well.

`installer` installs the wheel but does not download its dependencies.

### Arch Linux

```sh
sudo pacman -S --needed git python python-build python-installer \
    python-setuptools python-wheel python-dbus python-requests
```

Optional MPD support:

```sh
sudo pacman -S --needed python-mpd2
```

### Debian and Ubuntu

On releases providing these packages:

```sh
sudo apt update
sudo apt install git python3 python3-venv python3-build python3-installer \
    python3-setuptools python3-wheel python3-dbus python3-requests
```

Optional MPD support uses the `python3-mpd` package.

### Other distributions

Install the equivalent packages using your distribution's package manager.
The build and installation commands below stay the same.

Verify that the required Python modules are available:

```sh
python3 -c 'import build, installer, setuptools, requests, dbus, curses'
```

## 2. Obtain the source

The `auto-scroll` branch contains LRCLIB support and synchronized scrolling:

```sh
git clone --branch auto-scroll https://github.com/mrsteve0924/lyrics-in-terminal.git
cd lyrics-in-terminal
```

If you already have a checkout, use that checkout instead. Confirm the branch
with `git branch --show-current`.

## 3. Build a wheel outside the checkout

Run these commands from the source repository:

```sh
lyrics_build_dir="$(mktemp -d)"
git archive --format=tar HEAD | tar -xf - -C "$lyrics_build_dir"
python3 -m build --wheel --no-isolation "$lyrics_build_dir"
```

The wheel is written to `$lyrics_build_dir/dist/`. Build products stay in the
temporary source snapshot, keeping your development checkout clean.

`git archive HEAD` includes committed files only. Commit local development
changes first if you want them included.

Optionally run the tests against the same snapshot:

```sh
(
    cd "$lyrics_build_dir"
    python3 -m unittest discover -s tests
)
```

## 4. Install for your user

Skip this section if you want the pacman-managed installation below.

Create the application's private environment and install the wheel into it:

```sh
lyrics_venv="$HOME/.local/share/lyrics-in-terminal/venv"
python3 -m venv --clear --system-site-packages "$lyrics_venv"
"$lyrics_venv/bin/python" -m installer "$lyrics_build_dir"/dist/*.whl
```

`--system-site-packages` exposes the runtime dependencies installed by your
distribution. `--clear` recreates only this application's virtual environment;
the configuration and lyrics cache remain outside it.

Create the launcher on the first installation:

```sh
mkdir -p "$HOME/.local/bin"
ln -s "$lyrics_venv/bin/lyrics" "$HOME/.local/bin/lyrics"
```

Keep an existing launcher that already points to this environment; it does not
need to be recreated when updating. If a launcher exists but points elsewhere,
move it aside before creating this link.

Ensure `~/.local/bin` is on your PATH. If needed, add this to your shell's
startup configuration:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

Run the installed application from outside the source checkout:

```sh
cd "$HOME"
command -v lyrics
"$lyrics_venv/bin/python" -c 'import lyrics; print(lyrics.__file__)'
lyrics
```

The executable should resolve to `~/.local/bin/lyrics`, and the module path
should be inside the application's virtual environment.

### Updating a per-user installation

Update the source with `git pull --ff-only`, then repeat sections 3 and 4's
environment/install commands. Rebuilding the environment avoids depending on
newer installer options that may be missing on older distributions.

If Python itself is upgraded to a new minor version, recreate this environment
and reinstall the wheel using the new system Python.

## Arch: install through pacman

For a system-wide, pacman-owned installation, keep the following PKGBUILD in a
separate directory:

```sh
mkdir -p "$HOME/build/lyrics-in-terminal-pkg"
cd "$HOME/build/lyrics-in-terminal-pkg"
```

Save this as `PKGBUILD`:

```bash
pkgname=lyrics-in-terminal
pkgver=1.8.0.r0.g0000000
pkgrel=1
pkgdesc='Display lyrics from your music player, with synchronized scrolling'
arch=('any')
url='https://github.com/mrsteve0924/lyrics-in-terminal'
license=('MIT')
depends=('python' 'python-dbus' 'python-requests')
makedepends=('git' 'python-build' 'python-installer' 'python-setuptools' 'python-wheel')
optdepends=('python-mpd2: MPD player support')
source=("lyrics-in-terminal::git+https://github.com/mrsteve0924/lyrics-in-terminal.git#branch=auto-scroll")
sha256sums=('SKIP')

pkgver() {
    cd "$srcdir/lyrics-in-terminal"
    printf '%s.r%s.g%s' \
        "$(python -c 'from lyrics import __version__; print(__version__)')" \
        "$(git rev-list --count HEAD)" \
        "$(git rev-parse --short HEAD)"
}

build() {
    cd "$srcdir/lyrics-in-terminal"
    python -m build --wheel --no-isolation
}

check() {
    cd "$srcdir/lyrics-in-terminal"
    python -m unittest discover -s tests
}

package() {
    cd "$srcdir/lyrics-in-terminal"
    python -m installer --destdir="$pkgdir" dist/*.whl
    install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
```

Build/install as your regular user; makepkg requests sudo when needed for
dependencies and installation:

```sh
makepkg -si
pacman -Qo /usr/bin/lyrics
/usr/bin/lyrics
```

This installs the same package name as the existing AUR package. Subsequent
builds can use `makepkg -Cfsi`.

This recipe downloads the selected branch from GitHub, so local changes must be
committed and pushed first. To build committed local changes without pushing,
replace its source line with:

```bash
source=("lyrics-in-terminal::git+file:///absolute/path/to/lyrics-in-terminal#branch=auto-scroll")
```

Replace the example path with your actual repository path. Generated source,
wheel, and package files stay in the separate packaging directory by default.

## Test directly from a checkout

With the runtime dependencies installed, run this from the repository root:

```sh
python3 -m lyrics.lyrics_in_terminal
```

This executes the working tree, including uncommitted changes. Running that
command from another directory may load an installed version instead.

## Usage and configuration

Start playback in a supported MPRIS player such as VLC or Spotify, then run
`lyrics`. To select a player explicitly, use a command such as `lyrics vlc`.

Configuration is stored at `~/.config/lyrics-in-terminal/lyrics.cfg`, and
lyrics are cached under `~/.cache/lyrics/`. On the auto-scroll branch, `s`
toggles/resumes following, manual scrolling pauses following, and `q` quits.
Following needs both timed lyrics and playback-position information.

## References

- [Arch Linux Python package guidelines](https://wiki.archlinux.org/title/Python_package_guidelines)
- [Python build frontend](https://build.pypa.io/)
- [Python installer CLI](https://installer.pypa.io/en/stable/cli/installer/)
- [Python virtual environments](https://docs.python.org/3/library/venv.html)
