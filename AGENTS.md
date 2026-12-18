# homebrew-myupdate

Homebrew tap that ships one external command, `brew myupdate`.

- `cmd/brew-myupdate`: the command. Homebrew runs any executable `cmd/brew-*`
  in a tap as `brew *`. Keep it executable.
- `#:` lines at the top are the `brew help myupdate` text. Keep them in step
  with the argparse options and the README.
- Single file, Python 3 stdlib only: users install with `brew tap` and nothing
  else.
- Don't commit anyone's always-update list; it lives in `~/.config`.
