<p align="center"><img src="assets/banner.png" alt="BulbaOS recipes" width="100%"></p>

# BulbaOS recipes

Signed catalogs of native BulbaOS recipes. Each catalog points to portable `recipe.toml` files that `bulb` can verify and build in its bubblewrap sandbox.

- Repository: https://github.com/bulba-os/recipes
- BulbaOS: https://github.com/bulba-os/bulbaos
- Official recipes: [official/](official/), 10 recipes
- Community recipes: [community/](community/), 445 recipes
- Total: 455 recipes, 452 with a check phase
- Public keys: [keys/recipes-official.pub](keys/recipes-official.pub) and [keys/recipes-community.pub](keys/recipes-community.pub)

BulbaOS ships this GitHub catalog as its default recipe source (`/etc/bulb/repos.json`).

## Trust

### Official

The official catalog is reviewed by BulbaOS maintainers and signed with the official Ed25519 key. Official recipes target baseline `x86_64` and do not require CPU-specific compiler flags.

```text
d018ceeff3a6d52a601750681a0ffd701eb21af97095c108d5ed94257d9a7bc0
```

### Community

The community catalog uses the same recipe format, sandbox, and hash checks, but its recipes have not met the official review bar. It has a separate Ed25519 signing key. Building or installing a community recipe requires `--allow-community` or interactive confirmation.

```text
314d1509d390137391ddd714b628884c69d74421798de7b0ec41063d51e61ad5
```

A valid community signature proves that the catalog came from the community key holder. It does not grant BulbaOS official review status.

For both catalogs, the signature covers the exact bytes of `recipes.json`. Every downloaded TOML file must match the size and BLAKE3 hash recorded in that signed catalog. Private signing keys are not published in this repository. Verify the public key through a trusted channel before adding a repository.

## Repository URLs

| Catalog | Raw base URL | Signed catalog | Signature | Public key |
| --- | --- | --- | --- | --- |
| Official | `https://raw.githubusercontent.com/bulba-os/recipes/main/official/` | [recipes.json](https://raw.githubusercontent.com/bulba-os/recipes/main/official/recipes.json) | [recipes.json.sig](https://raw.githubusercontent.com/bulba-os/recipes/main/official/recipes.json.sig) | [recipes-official.pub](https://raw.githubusercontent.com/bulba-os/recipes/main/keys/recipes-official.pub) |
| Community | `https://raw.githubusercontent.com/bulba-os/recipes/main/community/` | [recipes.json](https://raw.githubusercontent.com/bulba-os/recipes/main/community/recipes.json) | [recipes.json.sig](https://raw.githubusercontent.com/bulba-os/recipes/main/community/recipes.json.sig) | [recipes-community.pub](https://raw.githubusercontent.com/bulba-os/recipes/main/keys/recipes-community.pub) |

For a fixed setup, replace `main` in these URLs with the desired commit SHA.

## Add repositories

Run these commands as root. `bulb repo add` stores the configuration in `/etc/bulb/repos.json` and records each key's BLAKE3 fingerprint.

```sh
sudo bulb repo add official \
  https://raw.githubusercontent.com/bulba-os/recipes/main/official/ \
  --kind recipe --trust official \
  --key d018ceeff3a6d52a601750681a0ffd701eb21af97095c108d5ed94257d9a7bc0

sudo bulb repo add community \
  https://raw.githubusercontent.com/bulba-os/recipes/main/community/ \
  --kind recipe --trust community \
  --key 314d1509d390137391ddd714b628884c69d74421798de7b0ec41063d51e61ad5
```

## Search, build, and install

```sh
# Search both enabled catalogs.
bulb recipe search jq
bulb recipe search bottom

# Inspect source, trust, and the signed TOML hash.
bulb recipe info fzf
bulb recipe info bottom

# Build a recipe into a local .bulb.
bulb build fzf --out build

# Build and install a recipe in one step (interactive search picks a row).
bulb recipe install fzf

# Build a community recipe with explicit consent.
bulb build bottom --allow-community --out build
bulb recipe install bottom --allow-community
```

Builds require `bubblewrap` (`bwrap`) and network access for recipe sources. Local recipe files require `--allow-local`:

```sh
bulb build ./recipe.toml --allow-local --out build
```

## Maintainer workflow

Recipe sources live in the main BulbaOS repository. Maintainers regenerate each catalog with `bulb-dev recipe-repo-add` using its private signing key, then publish `recipes.json`, `recipes.json.sig`, and the referenced TOML files together. Never commit or publish a private key.

From a BulbaOS checkout, `scripts/publish-recipe-repos.py` rebuilds and signs both catalogs, copies the public keys and banner, writes this README, and verifies every entry before staging the publish tree.
