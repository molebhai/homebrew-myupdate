# brew myupdate

Pick which outdated Homebrew packages to upgrade, from a checklist.

`brew upgrade` upgrades everything. `brew myupdate` runs `brew update`, lists
the outdated formulae and casks with their installed and new versions, and
upgrades only the ones you select. Packages you save start selected next time.

```
? Select packages to upgrade
↑/↓ move · space toggle · a all · s save as always · enter upgrade · q quit
Edit the whole always-upgrade list with brew myupdate --setup.

❯ ◉ firefox       cask     133.0 → 133.0.3  (always)
  ◉ git           formula  2.47.0 → 2.47.1  (always)
  ◯ node          formula  23.3.0 → 23.4.0

2 of 3 selected
```

## Install

```sh
brew tap molebhai/myupdate
brew trust --command molebhai/myupdate/myupdate
```

Homebrew runs commands from a third-party tap only once you trust them; the
second line trusts this one command. `brew myupdate` then works, and
`brew update` keeps it current.

Needs Homebrew on macOS or Linux and `python3` (macOS ships it with the
Command Line Tools, which Homebrew already requires). No packages to install.

To remove it: `brew untap molebhai/myupdate`.

## Use

```sh
brew myupdate            # outdated formulae and casks
brew myupdate --greedy   # also casks that update themselves or use version :latest
brew myupdate --setup    # change your always-upgrade list
brew myupdate --auto     # no checklist: upgrade only always-upgrade packages
```

| Key             | Action                                  |
| --------------- | --------------------------------------- |
| ↑ / ↓, `k`/`j`  | Move                                    |
| space           | Toggle the package                      |
| `a`             | Select all, or none if all are selected |
| `s`             | Save the selection as always-upgrade    |
| enter           | Upgrade the selected packages           |
| `q`, esc        | Quit without upgrading                  |

## The always-upgrade list

Some packages you always want upgraded; others you'd rather hold back. The
always-upgrade list holds the first kind: they start selected whenever they
are outdated.

The first time you run `brew myupdate`, it lists the packages you installed
(formulae you asked for, not their dependencies, and all casks) and asks which
to always upgrade. Press `q` to skip; it asks again next time.

To change the list later:

- `brew myupdate --setup` shows the same list, with your current choices
  selected. Toggle packages and press enter to save.
- `s` in the upgrade checklist saves which of the listed packages are selected.
  Packages not in that list keep their setting.

The list lives in `~/.config/brew-myupdate/always` (or
`$XDG_CONFIG_HOME/brew-myupdate/always`), one `formula:<name>` or
`cask:<name>` per line.

## Upgrade automatically every day

```sh
brew myupdate --schedule 08:00            # run brew myupdate --auto daily at 08:00
brew myupdate --schedule 08:00 --greedy   # same, with --greedy
brew myupdate --unschedule                # stop it
```

`--auto` skips the checklist and upgrades only the outdated packages on your
always-upgrade list. `--schedule` runs it from a launchd agent
(`~/Library/LaunchAgents/com.github.molebhai.brew-myupdate.plist`), so macOS
only; on Linux, run `brew myupdate --auto` from cron. Rerun `--schedule` to
change the time. While it is on, a manual `brew myupdate` says so at the
start. Output goes to `~/Library/Logs/brew-myupdate.log`. If the Mac
is asleep at that time, launchd runs it when it wakes.

Nobody is there to type a password, so a scheduled run skips casks whose
upgrade runs `sudo`: ones that install a `.pkg`, or remove system files or
services of the old version. It logs why, and they stay outdated and selected
for your next manual `brew myupdate`. If `brew update` or an upgrade fails, or
a cask is skipped, it shows a macOS notification pointing to the log.

## License

MIT
