# OpenTubeX Nix packages

A Nix flake and overlay for OpenTubeX on NixOS, other Linux distributions, and
macOS. The package wraps the official release builds with their bundled
Electron.

| Platform          | Systems                                                       |
| ----------------- | ------------------------------------------------------------- |
| Linux             | `x86_64-linux`, `aarch64-linux`                               |
| macOS 14 or newer | `x86_64-darwin` for Intel, `aarch64-darwin` for Apple Silicon |

On Linux, the package adds desktop icons and the `opentubex://` link handler,
and its launcher provides FFmpeg, FFprobe, and yt-dlp from Nixpkgs. On macOS,
it installs `Applications/OpenTubeX.app` with the release's ad-hoc signature and
an `opentubex` command.

## Install

These commands need the `nix-command` and `flakes` features. With a standalone
Nix installation, enable them in `~/.config/nix/nix.conf`:

```conf
experimental-features = nix-command flakes
```

Install OpenTubeX into your profile, or run it once without installing:

```sh
nix profile add github:OpenTubeX/nix#opentubex
nix run github:OpenTubeX/nix#opentubex
```

Update a profile installation with `nix profile upgrade opentubex`. If you
installed it without `#opentubex`, `nix profile list` shows the name to use.

### NixOS, nix-darwin, and Home Manager

Add the flake to your configuration's inputs:

```nix
inputs.opentubex.url = "github:OpenTubeX/nix";
```

Pass the inputs to your modules with `specialArgs = { inherit inputs; };`
(`extraSpecialArgs` for standalone Home Manager), then add the package:

```nix
{ inputs, pkgs, ... }:
{
  environment.systemPackages = [
    inputs.opentubex.packages.${pkgs.stdenv.hostPlatform.system}.opentubex
  ];
}
```

Home Manager uses `home.packages` instead of `environment.systemPackages`. To
update, run `nix flake update opentubex` and rebuild.

The package outputs use this flake's tested Nixpkgs pin. To build against your
own Nixpkgs instead, add `inputs.opentubex.overlays.default` to
`nixpkgs.overlays` and use `pkgs.opentubex`.

### Configurations without flakes

A NixOS configuration that doesn't use flakes, such as a plain
`/etc/nixos/configuration.nix`, can add this repository as a Nix channel. This
needs no experimental features. Add the channel:

```sh
sudo nix-channel --add https://github.com/OpenTubeX/nix/archive/main.tar.gz opentubex
sudo nix-channel --update opentubex
```

Then add the package to your configuration:

```nix
{ pkgs, ... }:
{
  environment.systemPackages = [
    (pkgs.callPackage <opentubex/package.nix> { })
  ];
}
```

Home Manager uses `home.packages` instead of `environment.systemPackages`. The
package builds with your configuration's Nixpkgs instead of this flake's tested
pin. Rebuilds don't need network access for the channel. To update OpenTubeX
along with the rest of the system, run `sudo nixos-rebuild switch --upgrade-all`.
Nix checks the channel for a new release at most once an hour.

## Channels

The flake only follows releases. There is no nightly package.

Most systems use Nixpkgs unstable. Intel Macs use the separate
`nixpkgs-x86_64-darwin` input, pinned to Nixpkgs 26.05, the last release that
supports `x86_64-darwin`. Keep that in mind when you override either input.

## Publishing

When a release in [OpenTubeX/OpenTubeX](https://github.com/OpenTubeX/OpenTubeX)
is published, it sends this repository an `opentubex-release` dispatch with the
tag. The **Build and update Nix packages** workflow then:

1. writes the release version, asset names, and SHA-256 digests to
   `release.json`, and refuses releases older than the current one;
2. builds the package on all four systems and checks the bundled runtime;
3. checks the signatures of both macOS app bundles;
4. commits the new `release.json` to `main` in a GitHub-signed commit once
   everything passes, unless `main` changed in the meantime.

You can also run the workflow manually. Without a `releaseTag` it uses the
latest release.

## Maintainer setup

- The workflow only uses the automatic `GITHUB_TOKEN` and needs no other
  secrets, signing keys, or binary cache.
- The `PUSH_TOKEN` secret in OpenTubeX/OpenTubeX needs write access to this
  repository to send the dispatches.

## Tests

The workflow also builds and checks every push and pull request. To prepare and
check an update locally, install Python 3, the
[GitHub CLI](https://cli.github.com), and Nix, then run:

```sh
python3 scripts/update.py
python3 -m unittest discover -s scripts -v
nix fmt -- --check flake.nix package.nix
nix flake check --no-build --all-systems
nix build .#opentubex --print-build-logs
```

`scripts/update.py --tag v0.34.1-beta` selects a specific release. A local build
only covers your own system.
