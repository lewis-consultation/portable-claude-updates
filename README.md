# Portable Claude updates

This is the public update channel for **Portable Claude** USB sticks. Developed by Lewis Consultation.

Every Portable Claude stick checks here for app updates when it has internet. Nothing here is secret, and a stick needs no account or password to read it.

## How updates stay safe

- Each release holds two files: `core-<version>.tgz` (the app) and `manifest.json`.
- `manifest.json` contains the version, the app file's SHA-256 checksum and the release notes, signed twice: with **Ed25519** and with **ML-DSA-65** (FIPS 204, a post-quantum signature). **Both must verify.**
- Every stick has the public keys built in (`kit/update-public.pem` and `kit/update-public-mldsa65.pem`, also published here as [`update-public.pem`](update-public.pem) and [`update-public-mldsa65.pem`](update-public-mldsa65.pem)). Before downloading anything, the stick checks both signatures. Then it checks the downloaded file against the signed checksum. Anything that doesn't match is refused and reported to the owner.
- The developer tools pack (release `devtools`) works the same way: `devtools.json` is signed with both keys and lists each archive's checksum.
- Sticks from before version 3.1.0 only knew the Ed25519 key. Version 3.1.0 is the migration release: those sticks accept it on its Ed25519 signature, it installs the ML-DSA-65 key, and from then on they require both. Kit files only change through updates that already passed every check, so the key can't be removed later.
- The signing key never leaves the publisher's computer. It isn't on GitHub, on any stick, or in any backup. So even someone who could change this repository couldn't make sticks install a modified app.
- A new version is installed at the next start, and the previous version is kept, so a stick can always go back.

Public key fingerprints (SHA-256 of the DER-encoded keys):
- Ed25519: `161a47aca96510267c47054471885e3b56b7d4958a22cc58b612e4a0c9e90d65`
- ML-DSA-65: `23416d992b70e5ac7ea11989ff6fc02337ba9bd597152f2d0bf18fb6bc6555d5`

Check them yourself (ML-DSA needs OpenSSL 3.5 or newer):

```
openssl pkey -pubin -in update-public.pem -outform DER | shasum -a 256
openssl pkey -pubin -in update-public-mldsa65.pem -outform DER | shasum -a 256
```

## What updates contain

The app's screens and engine, and the stick's instructions and checks for Claude. Claude Code itself updates from Anthropic's own release channel, checked against Anthropic's checksums. Owners' notes, projects and sign-ins are never part of an update, and they stay encrypted on each owner's stick.

## Publishing (Lewis Consultation)

```
# bump "version" in app/package.json, then:
node app/scripts/publish-core.mjs --public --notes release-notes/<version>.md
```

The script runs the tests, signs the release with the key on the publishing computer, and creates a GitHub release here marked **Latest**. Sticks read `releases/latest/download/manifest.json`.
