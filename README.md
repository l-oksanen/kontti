# kontti

Run Claude Code in an [apptainer](https://apptainer.org) container that
sees only its own home directory: on your own machine, where Claude Code
would otherwise run with all your files and credentials, and on hosts
shared with others, such as an HPC cluster, where a careless permission
(a file or directory of someone left writable by everyone, say) is
easily overlooked.

The container's home is a directory of the host, `~/claude` by default,
mounted at the same path. Nothing else of the host is visible: not your
home, not the site's own binds (shared work and project directories),
not your processes, not your
environment (`SSH_AUTH_SOCK` among it; only `TERM`, `COLORTERM`,
`LEAN_NUM_THREADS` and the job information of Slurm
`SLURM_JOB_ID`, `SLURM_CPUS_PER_TASK`, `SLURM_MEM_PER_NODE`,
`SLURM_JOB_END_TIME` pass: Lean would count the cores of the node, not
of the allocation, without `LEAN_NUM_THREADS`).

The container runs as you. What keeps it from your desktop is the
network: on a desktop, the X server, D-Bus, ibus and kitty's remote
control listen on abstract Unix sockets, which belong to the network,
not to the file system, and let in any process of your user (`ss -xl |
grep @` lists them, `xhost` shows `SI:localuser:`). With
`network=isolated`, the default on your machine, the container has a
network of its own with only loopback, and reaches the internet through
a proxy that the launcher runs on the host for the length of the run
(`http_proxy`,
`https_proxy`; a Unix socket bound into the container, outside the
home). The proxy connects only to public addresses: not to the services
of the host or of the local network. Claude Code, git over https, curl,
uv, elan and lake go through it; git over ssh does not work. The host
needs python3 for the proxy. With `network=host`, the default on a
host of `kontti install`, the container shares the network of the host,
and its proxy settings: the compute nodes of a cluster often reach the
internet only through a proxy of the site, which the proxy of
`network=isolated` would bypass. The container then reaches what the
host reaches: the services of other users of the host listening on
`localhost`, and the site's internal network.

Claude Code, its login and the toolchains live in
the home, and Claude Code updates itself there. The image has elan (the
Lean toolchain manager; new versions come with a new image), which
installs the toolchain a project names in `lean-toolchain` into
`~/.elan` of the home when it is first used: about 3 GB per Lean
version. Likewise uv for Python: `uv sync` installs the Python of
`requires-python` (`.python-version`) into the home and the project's
dependencies into its `.venv`. And rustup for Rust: `rustup default
stable` (or a project's `rust-toolchain.toml`) installs a toolchain into
`~/.rustup`, and `cargo install` into `~/.cargo`. `examples/` has a
Hello world of Lean and of Python.

Besides git, ripgrep, jq and the usual command-line tools, the image has
a C and C++ compiler (`build-essential`, `pkg-config`), Graphviz,
PDF and DjVu tools (poppler, qpdf, mupdf, djvulibre), ImageMagick, cairo
and a font, fish, bubblewrap (the sandbox of Claude Code), sqlite3, xxd
and tree. TeX is not in the image: TinyTeX in the home, whose `tlmgr`
installs a package when a document needs it, runs with the libraries of
the image.

A fish package ([fisher](https://github.com/jorgebucaran/fisher)
layout): `kontti build` and `kontti install` run on your machine; the
launcher `kontti.sh` is POSIX sh, so the host needs only apptainer.

## Install

```fish
fisher install l-oksanen/kontti
```

Building needs apptainer with `--fakeroot` (unprivileged; Ubuntu:
`ppa:apptainer/ppa`, and a range in `/etc/subuid`, added with `sudo
apptainer config fakeroot --add $USER`).

## Use

```fish
kontti build          # the image, from kontti.def
kontti image          # its path
kontti install HOST   # ~/bin/kontti and ~/images/kontti.sif on HOST, over ssh
```

On the host (`~/bin/kontti`, unless `~/bin` is on `PATH`):

```sh
kontti claude [ARG...]      # Claude Code, installed at the first run
kontti shell                # bash, e.g. to install toolchains
kontti exec COMMAND [ARG...]
kontti config               # the settings
```

The working directory is the current one if it is inside the home, the
home otherwise. `/tmp` is `${TMPDIR:-/tmp}/kontti-$USER` of the host.
The settings, with their defaults, can be changed in
`~/.config/kontti/config` of each machine (`~/` allowed):

```
home=~/claude
image=~/.local/share/kontti/kontti.sif
network=isolated
```

`KONTTI_HOME` and `KONTTI_IMAGE` in the environment, if set, override
`home` and `image` for one run: several agents, say, each with a home
and an image of its own.
The image is in `$XDG_DATA_HOME` if that is set. `kontti install` makes
`~/images/kontti.sif` the default image of the launcher on the host,
and `host` its default network.
`kontti build` writes the image of kontti to the default path of the
local launcher (`kontti image`), and `kontti install` copies it to that
of the launcher on the host. Both ignore the setting `image`, which
chooses what the launcher runs: an image of your own can build on the
image of kontti and add tools,

```
Bootstrap: localimage
From: {{ base }}

%post
    apt-get update
    apt-get install -y --no-install-recommends ...
    rm -rf /var/lib/apt/lists/*
```

built with `apptainer build --fakeroot --build-arg base=(kontti image)
IMAGE DEF` and run with `image=IMAGE`.
`kontti install` also gives Claude's commits an identity (`Claude
<noreply@anthropic.com>`, unless the home has one), copies the
terminfo entry of `$TERM` into `~/.terminfo` of the host if the host
lacks it (tmux refuses a terminal it does not know, e.g. kitty's), and
skips the image if the host has the same one.
The launcher and the image stay outside the home, where Claude could
change them.

## Git in the home

Run git in a repo of the home only inside the container (`kontti exec
git ...`). A repo can make git run commands (`core.fsmonitor`,
`core.pager`, hooks); git run on the host would run them outside the
container. The same goes for pushing into a repo of the home over ssh,
which runs its hooks: give git the launcher, and the absolute path,
which is the same inside and outside:

```sh
git push --receive-pack='bin/kontti exec git-receive-pack' HOST:/home/me/claude/work/repo ...
git fetch --upload-pack='bin/kontti exec git-upload-pack' HOST:/home/me/claude/work/repo ...
```

## Checking a new host

1. `kontti install HOST` (here), then on the host `kontti exec sh -c
   'ls / ~ ~/..; env'`: `/` lists only the image, `~` is the home, the
   directory above it holds only the home, and the environment has
   nothing of the host's (no `SSH_*`, no work or project directories).
   Look for the site's own directories too (shared work, project and
   application directories): they must be missing. A site may forbid `--no-mount bind-paths`; then kontti
   fails, and must not be used there as it is. With `network=isolated`
   (see 3), `kontti exec sh -c 'grep -c @ /proc/net/unix; curl -sI
   https://example.com'` prints 0 (no abstract sockets) and the headers.
2. `kontti claude` in a directory under the home (Claude Code asks for
   trust in the home itself at every start): installs Claude Code; log
   in with the URL it prints.
3. Sessions that outlive the connection: tmux on the host, e.g. `tmux
   new -A -s NAME 'kontti claude'`. On a cluster, long sessions may have
   to run in a job: tmux on the login node, and in it e.g. `srun --pty
   ... kontti claude`. Check that apptainer and the network work on the
   compute nodes. With `network=host`, the default, the proxy settings
   of the site (`http_proxy` and the like, e.g. from a module) reach the
   container. If the nodes reach the internet without them, and
   apptainer there allows `--net --network none`, set `network=isolated`
   in `~/.config/kontti/config` of the host. For 24-bit colours in tmux, tmux must
   know that the terminal takes them, and Claude Code needs
   `COLORTERM=truecolor` (ssh does not pass it), e.g. in `~/.tmux.conf`
   of the host (here for kitty; `mouse` scrolls with the wheel):

   ```
   set -sa terminal-overrides ',xterm-kitty:Tc'
   set-environment -g COLORTERM truecolor
   set -g mouse on
   ```
4. Hooks stay inside: in a repo of the home, a `post-receive` hook that
   writes a file outside the home must fail when pushed to as above.
   Check on the host, not in the hook's output: inside the container,
   the directories above the home are scratch directories of apptainer.
