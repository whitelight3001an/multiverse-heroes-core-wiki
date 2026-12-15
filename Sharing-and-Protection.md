# Sharing and Pack Protection

Back to [Home](README.md)

## Multiplayer

- Install the mod on the server and on every client.
- The server sends hero definitions to players and shares the pack's `assets/` files (textures, sounds), which clients cache. If a texture or sound is missing on a client, put the same pack into that player's `.minecraft/mvhc/` folder too.
- Only operators can build packs from the Studio on a server.
- With `free_select: false` in `config.json`, only operators can assign heroes.
- 2.0.0 specifics: `pack.json` `custom_blocks`/`entities`/`statuses` and the `quests/`, `dialogues/`, `structures/` folders are loaded on the server like the other pack data. Appearance layers and appendages sync to clients automatically; client visuals and custom entity **models** need the pack's `models/` and textures available on each client (the asset share covers them as before). The Java `/mvhc export bedrock` command still converts only items/recipes/icons/text; the separate Bedrock add-on build compiles the full pack including custom blocks and entities.

## Sharing a pack

You can share a pack in two ways:

- **As a folder**: zip the `mvhc/<pack>/` folder. Anyone can open and edit it.
- **As a `.mvhcpack` file**: export it from the Studio's **Build** tab. It loads straight from the file.

## Sharing one hero (`.mvhchero`, 1.9.0)

`/mvhc share export <hero> <path>` (operators) packs one hero into a single `.mvhchero` file:

- `heroes/<hero>.json`, the pack's `pack.json`, every animation / model / effect / sound / item record the hero refers to, and the pack's `assets/<pack>/` files (each up to 256 KB, 2 MB total).
- `share.json` with the format, pack and hero ids, author name and an **Ed25519 signature** (public key and fingerprint included; the sender's author key is created on first use).

`/mvhc share import <path>` (operators) verifies the signature, validates the pack with the normal checks, writes it into `.minecraft/mvhc/<pack>/` and reloads the packs. Import refuses when the pack id already exists or the hero is a built-in hero, and rejects unsafe paths or oversized entries. Files keep the original pack id, so references inside the hero stay valid. The command reports whether the signature was verified.

## Sealing (author protection)

Sealing protects the work of pack authors.

**Author key.** The first time you seal a pack, the mod creates an Ed25519 key pair in `.minecraft/mvhc/author/key.json`. The private key never leaves your computer. Your author name is your player name plus the first 8 characters of your key's fingerprint, for example `Alice#1a2b3c4d`. Anyone can pick a name, but only your key can produce that fingerprint.

**What sealing does:**

- Every file in the pack is hashed and signed with your key (`seal.json` and `seal.sig`).
- The exported `.mvhcpack` is encrypted (AES-256-GCM). File names and JSON are not readable in the raw file.
- If you do not allow remixing, node graphs are compiled to a binary form, with layout and node names stripped.

**Pack states:**

| State | Meaning | Studio | Template / remix |
|---|---|---|---|
| Open | Not sealed | Editable | Yes |
| Sealed (yours) | Seal is valid and your key matches | Editable; each build re-seals | Yes |
| Sealed (other) | Seal is valid, someone else's | Cannot be opened or copied | Only if the author allowed remixing |
| Tampered | Signature or a file hash does not match | The pack is **not loaded**; `/mvhc issues` says why | No |

Editing your own sealed folder by hand does not break it. You get a warning to re-seal before sharing.

**Remixing.** If the author allowed remixing, **From hero** can use the pack as a template. The new pack records where it came from (`derived_from`), and that record stays even after you edit it.

**On servers.** The logic graphs of a sealed pack are never sent to clients; they only run on the server. A sealed pack can only be changed with an upload signed by the author's key.

**Back up your key.** If you lose `author/key.json`, you cannot edit or re-seal your sealed packs again, and there is no recovery. The Studio can export the key to a file and import it back. Keep that file private.

### What it does not do

The game has to open the pack on the player's computer, so sealing is strong hardening, not unbreakable DRM. Someone with reverse-engineering skills can still extract it.

What it does stop:

- reading the pack with a zip tool or text search
- copying it through the Studio
- loading a tampered pack silently
- sending logic to other clients

It also proves who the author is.

## 2.0.0 notes

- Sealing, author keys and `.mvhchero` share files still cover the 2.0 pack data. A sealed pack's graphs (including the new V191–V240 nodes) stay server-side; the client only receives synced state (appearance layers, appendages, disguises, shields/bars, etc.).
- Bedrock add-on parity is a build-time port (`bedrock/`); sealed pack limits on Bedrock follow the add-on's compiled output, not the Java security model. See [Bedrock Parity](Bedrock-Parity.md).

## Commands

- `/mvhc pack info <pack>`: state, author, license and origin (anyone)
- `/mvhc pack verify <pack>`: re-checks the files and the signature (operators)
