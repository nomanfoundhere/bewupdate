<p align="center">
  <img src="homebew.png" alt="homebew" width="360">
</p>

# bewupdate

A system update that isn't.

`bewupdate` runs a long, convincing software update in your terminal:
package fetches with progress bars, kernel module rebuilds, maintenance
spinners, the agonizing stall at 87%. Two or three times per run it stops
and asks permission before installing something, and you get to say `y`
or `n` like it matters. Nothing is downloaded. Nothing is installed.
Nothing on your machine changes. The update consists entirely of looking
nice.

It exists because running updates is oddly satisfying to watch, and real
systems refuse to need updating on demand.

<p align="center">
  <img src="themes/brew.gif" alt="bewupdate demo" width="720">
  <br>
  <sub>demo recorded at <code>--speed 15</code>; the real thing takes its time</sub>
</p>

## Install

The correct way, given the name:

```sh
brew install nomanfoundhere/tap/bewupdate
```

Or the direct way:

```sh
curl -fsSL https://raw.githubusercontent.com/nomanfoundhere/bewupdate/main/bewupdate \
  -o /opt/homebrew/bin/bewupdate && chmod +x /opt/homebrew/bin/bewupdate
```

Or clone and symlink:

```sh
git clone https://github.com/nomanfoundhere/bewupdate.git
ln -s "$PWD/bewupdate/bewupdate" /opt/homebrew/bin/bewupdate
```

Any directory on your PATH works; `/usr/local/bin` for Intel Macs and
most Linux boxes.

## Use

```sh
bewupdate                     # one full update, about 3 minutes
bewupdate --forever           # updates until you stop it
bewupdate --theme pacman      # in the Arch dialect
bewupdate --time 10           # stretch the show to ~10 minutes
```

| Option | Effect |
|--------|--------|
| `--forever` | endless updates; prompts answer themselves |
| `-y`, `--yes` | one unattended run, prompts answer themselves |
| `--time N` | stretch or shrink the run to about N minutes |
| `--speed X` | speed multiplier (`--speed 2` is twice as fast) |
| `--theme NAME` | `brew` (default), `apt`, `pacman`, `macos`, `npm`, `docker`, `cargo`, `pip`, or `dnf` |

`y` installs the component (it does not), `n` defers it to the next
cycle (there is no next cycle). Ctrl-C aborts cleanly and reports that
your system remains exactly as it was, which was always true.

## Theme showcase

Every theme, recorded at `--speed 15`:

<details><summary><b>apt</b> — Get: lines, status-bar percentages, packages kept back</summary>
<p align="center"><img src="themes/apt.gif" alt="apt theme" width="640"></p>
</details>
<details><summary><b>pacman</b> — :: database sync, MiB/speed columns, parallel downloads</summary>
<p align="center"><img src="themes/pacman.gif" alt="pacman theme" width="640"></p>
</details>
<details><summary><b>macos</b> — softwareupdate items, bare Progress: percentages</summary>
<p align="center"><img src="themes/macos.gif" alt="macos theme" width="640"></p>
</details>
<details><summary><b>npm</b> — the reify gauge, deprecation WARNs, vulnerabilities on exit</summary>
<p align="center"><img src="themes/npm.gif" alt="npm theme" width="640"></p>
</details>
<details><summary><b>docker</b> — layers pulled by hash, megabyte counts, the digest</summary>
<p align="center"><img src="themes/docker.gif" alt="docker theme" width="640"></p>
</details>
<details><summary><b>cargo</b> — a compile waterfall behind the Building gauge</summary>
<p align="center"><img src="themes/cargo.gif" alt="cargo theme" width="640"></p>
</details>
<details><summary><b>pip</b> — Collecting/Downloading pairs, the resolver taking a while</summary>
<p align="center"><img src="themes/pip.gif" alt="pip theme" width="640"></p>
</details>
<details><summary><b>dnf</b> — rpm columns, metadata expiration, Complete!</summary>
<p align="center"><img src="themes/dnf.gif" alt="dnf theme" width="640"></p>
</details>

## What a run looks like

Each run assembles its own setlist from a pool of phases: security
patches by CVE number, firmware staging with a stern warning about not
powering off, compiling a kernel from source, package database
migrations, CA certificate updates, locale generation, checksum
verification, service restarts, autoremoval of packages that were never
there. No two updates are the same, which is more than real updaters
can say.

The downloads behave like downloads. Every package draws a speed
personality: some saturate the pipe at 90 MB/s, some crawl in from a
server in a basement at 200 kB/s, some stall mid-bar, and roughly one
in twelve slips backward. Two or three sometimes download in parallel
on interleaved bars. Mirrors time out and fail over, checksums
mismatch and retry, dependency conflicts get resolved at depth 14,
and sometimes everything waits on `/var/lib/bew/lock` first. The disk
space check always barely passes. Some packages have been kept back.

Each theme renders in its manager's native style, down to the progress
bars: brew draws curl's bare hash rows, docker counts megabytes into
`Pull complete` per layer, pacman lays out its MiB/speed columns, pip
does the heavy-line bar with an ETA, cargo compiles a waterfall behind
a `Building` gauge, and macOS just announces `Progress: 47%`. Phases
are gated per ecosystem too — kernel modules only rebuild where a
kernel plausibly lives (apt, dnf, pacman). The default is `brew`, as
the name demands: `==>` arrows, taps updating, bottles pouring into
`/opt/homebrew/Cellar` with the 🍺 to prove it. npm deprecates packages
you never asked for and finds vulnerabilities on the way out, docker
pulls layers by hash and prints the digest, cargo finishes a release
build with warnings ignored, pip defaults to user installation because
site-packages is not writeable, and dnf asks `Is this ok [y/N]:`
the way it always has.

## Requirements

Bash 3.2 or later: it runs on a stock Mac with no dependencies, and on
any Linux. Piped output drops the colors and cursor tricks
automatically, and `NO_COLOR` is respected.

## FAQ

**Does it ever touch my system?**
No. The script contains no file writes, no network calls, and no commands
other than printing and sleeping. Read it: it's one file.

**What happens if I say n to everything?**
The components are deferred and will be retried next cycle. The next
cycle's version numbers are freshly invented, so the same component may
come back older. Updates deferred long enough resolve themselves, here as
elsewhere.

**Why were 3 packages kept back?**
Nobody has ever known.
