# codex-pet-by-giho

Codex pet collection by Giho.

Each pet lives in `pets/<pet-id>/` and is packaged for `~/.codex/pets/<pet-id>/`:

- `pet.json`
- `spritesheet.webp`

## Pets

| ID | Display name | Description |
| --- | --- | --- |
| `bitdori` | Bitdori | A compact bilingual Codex companion for focused, practical work. |
| `blue-proof-penguin` | Blue Proof Penguin | A pixel-art blue-hooded penguin Codex pet that values practical fixes, exact logs, and real verification. |

## Install locally

```bash
mkdir -p ~/.codex/pets
cp -R pets/bitdori ~/.codex/pets/
cp -R pets/blue-proof-penguin ~/.codex/pets/
```

Restart Codex after copying pets.
