# Dapr release

A reproducible development and testing environment for working on [Dapr](https://github.com/dapr/dapr) releases.

## What's in this repo

- `flake.nix` / `flake.lock`: a Nix flake with a dev shell ("Dapr release development & testing environment") that provides ansible, opentofu, go, python, kubectl, helm and k9s, plus supporting tools such as jq, yq and golangci-lint.
- `.envrc`: loads the flake automatically with [direnv](https://direnv.net/) (`use flake`).
- `scripts/check-flake.sh`: a smoke test that runs `nix flake check`, builds the dev shell and checks the tools in it on the current host (Linux, macOS or WSL).
- `.github/workflows/flake.yml`: CI that runs the smoke test on Linux and macOS.

## Getting started

You need [Nix](https://nixos.org/download) with flakes enabled.

Enter the dev shell:

```sh
nix develop
```

Or, with direnv installed, allow the `.envrc` once and the shell loads whenever you `cd` into the repo:

```sh
direnv allow
```

Run the smoke test:

```sh
./scripts/check-flake.sh
```

## Learn more

- [Dapr](https://github.com/dapr/dapr): the Dapr runtime
- [Dapr community](https://github.com/dapr/community): governance, meetings and how to get involved
