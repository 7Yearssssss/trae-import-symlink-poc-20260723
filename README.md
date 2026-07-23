# TRAE Import Symlink Security PoC

This repository is a bounded proof of concept for an authorized security report.
It demonstrates that TRAE's single-file import flow may follow a dangling symlink
and create a file outside the directory selected by the user.

## Safety

- The payload only creates a fixed canary file and opens macOS Calculator.app.
- It does not read user data, access the network, persist a reverse shell, or
  modify an existing target file.
- Reproduce only in a disposable `fake-home` directory with `ZDOTDIR` set to
  that directory. Do not select a repository placed directly in a real home
  directory.

## Repository layout

```text
import-link -> ../.zshenv
import-calculator-zshenv.txt
```

The full reproduction procedure and affected-version details are maintained in
the corresponding private vulnerability report.
