# codez

![Rust](https://img.shields.io/badge/rust-stable-dea584?logo=rust)
![Platform](https://img.shields.io/badge/platform-macOS%20·%20Linux-lightgrey)
![License](https://img.shields.io/badge/License-MIT-green)
![TUI](https://img.shields.io/badge/TUI-ratatui-cba6f7)

A terminal dictionary of status and error codes. Type a code and read what it
means, why it occurs and how to fix it.

![codez browser on the git domain](docs/screenshots/browse.png)

codez is a sibling of [httpz](https://github.com/Gaurgle/httpz),
[clockz](https://github.com/Gaurgle/clockz) and
[noiz](https://github.com/Gaurgle/noiz).

## Features

- **Ten domains, 236 entries.** HTTP status codes, shell exit codes, curl,
  git, Rust compiler errors, Docker, Podman, Bluetooth LE (HCI, ATT, SMP),
  LE Audio and errno (C, POSIX, Zephyr).
- **Two modes, one rule.** With a query, codez prints the answer and exits.
  With no query, it opens the browser.
- **Live search.** The list filters while you type. A domain name such as
  `git` filters to that domain.
- **A detail pane.** Each entry has a summary. An entry can also have a
  longer explanation, a fix hint and a source reference.
- **Safe in a pipe.** Piped output is always plain text. `--plain` forces
  plain text in a terminal.
- **Data as TOML.** Each domain is one file in `data/`, compiled into the
  binary.

## Install

You need the Rust toolchain.

```bash
git clone https://github.com/Gaurgle/codez.git
cd codez
cargo install --path .
```

## Usage

```bash
codez                  # browse everything
codez --http           # browse, starting on HTTP status codes
codez 404              # print the match with its detail, then exit
codez --git rejected   # look up inside one domain
codez 404 --plain      # plain text in a terminal
```

![codez 404 lookup](docs/screenshots/lookup.png)

| Flag | Domain |
|------|--------|
| `--http` | HTTP status codes |
| `--exit` | Shell exit codes |
| `--curl` | curl exit codes |
| `--git` | git errors |
| `--errno` | C, POSIX and Zephyr errno |
| `--ble` | Bluetooth LE error codes |
| `--leaudio` | Bluetooth LE Audio codes |
| `--rust` | Rust compiler error codes |
| `--docker` | Docker exit codes |
| `--podman` | Podman exit codes |
| `--plain` | Force plain output |

If you pass more than one domain flag, the one highest in this table wins.

The default view hides `errno`, because it is large. `codez --errno` shows
it.

## Keys

| Key | Action |
|-----|--------|
| type | Filter the list |
| `↑` `↓` | Move the selection |
| `←` `→`, `Tab` `Shift-Tab` | Switch domain |
| `Esc` | Clear the search, or quit when the search is empty |
| `Ctrl-C` | Quit |

In the `all` view, each row shows a tag with its domain.

## Add codes

Each domain is a TOML file in `data/`, for example `http.toml`. To add a
code, add an `[[entry]]` block and build again.

```toml
[[entry]]
code = "404"
name = "Not Found"
group = "4xx Client"
summary = "Resource missing"
detail = "The server has no representation for this resource, or hides its existence."
fix = "Check the URL/path; may be auth-masked (see 403)."
ref = "RFC 9110 15.5.5"
```

`code`, `name`, `group` and `summary` are required. `detail`, `fix` and
`ref` are optional. A new domain is a new TOML file and a new `Category` arm
in `src/model.rs`.

## Credits

Built with [ratatui](https://github.com/ratatui/ratatui),
[crossterm](https://github.com/crossterm-rs/crossterm) and
[clap](https://github.com/clap-rs/clap).

## License

MIT
