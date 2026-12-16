# dotfiles

macOS: zsh, Ghostty, tmux, yabai/skhd, Homebrew packages, beets.

```sh
git clone git@github.com:<you>/dotfiles.git ~/dotfiles
~/dotfiles/install.sh
```

Re-runnable, though `brew bundle` upgrades outdated packages so it isn't purely
additive. Prints the remaining manual steps at the end.

## Notes

`zshenv` is environment only, `zprofile` sets Homebrew's PATH at login, `zshrc`
is interactive-only. Volta, rustup and bun aren't installed — the shell config
just guards against their absence.

The yabai sudoers rule pins the binary's SHA, so redo it after every upgrade.
Same for Accessibility. The scripting addition also needs
`sudo nvram boot-args=-arm64e_preview_abi` and a reboot on Apple Silicon — not
set here.

`mactex-no-gui` is the full TeX Live (a ~7 GB download, includes biber and
latexmk). Its pkg installer needs sudo, so `brew bundle` asks for a password.
The binaries land in `/Library/TeX/texbin`, which `path_helper` adds from
`/etc/paths.d/TeX` — open a new terminal after installing.
`sudo tlmgr update --self --all` updates packages between the yearly releases.

## photos

`photos.zsh` defines `ricoh`, which rsyncs the GR IIIx card: JPGs to
`~/Pictures/JPG` and `/Volumes/Media/MEGA/Photos/JPG`, DNGs to `.../RAW`.
`ricoh -n` dry-runs it. It's additive, so rejects culled from a destination
come back on the next import. `RICOH_CARD`, `RICOH_JPG` and `RICOH_ARCHIVE`
override the paths.

## gdrive

`gdrive/gdrive-backup` copies Google Drive to `/Volumes/Media/gdrive/current`
with rclone; a launchd agent runs it nightly at 03:15 (log:
`~/Library/Logs/gdrive-backup.log`). It's additive: deletions in Drive are not
propagated, and when a file changes its old copy moves to
`gdrive/changed/<timestamp>/` instead of being overwritten. Docs, Sheets and
Slides are exported as docx/xlsx/pptx; shortcuts are skipped. It exits quietly
if Media isn't mounted, so nothing lands on the boot disk.

The remote is read-only (`scope=drive.readonly`); its OAuth token lives in
`~/.config/rclone/rclone.conf`, untracked, with a personal OAuth client (rclone's
shared one hits Google's sign-in rate limit). That client is in Testing, which
Google won't publish without verification, so the token expires every 7 days:
the script then posts a notification to run `rclone config reconnect gdrive:`.
It also notifies on any other failed run. `gdrive-backup --dry-run` previews;
other arguments go to rclone. `launchctl kickstart gui/$(id -u)/local.gdrive.backup`
runs the agent now.

## beets

One uv tool env: beets plus `beets/plugins.txt`, pinned in
`beets/constraints.txt`. Re-pin after upgrading:

```sh
uv pip freeze --python ~/.local/share/uv/tools/beets/bin/python \
  | sort > beets/constraints.txt
```

Discogs token: `~/.config/beets/secrets.yaml`, untracked, pulled in by
`config.yaml`'s `include`, seeded by `install.sh`. Keep the placeholder
non-empty or the plugin falls into OAuth and prompts on every command.

`ffmpeg` and `sox` are for `convert` (the `aiff` format uses sox) and the
`replaygain` ffmpeg backend.
