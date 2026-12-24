# oblio-archive

Oblio's package archive: the place Oblio machines get Oblio's own packages from, with apt, next to Debian's.
It is published at <https://oblio-os.github.io/oblio-archive/>.

Nothing is built here. Packages are built and released by their own repositories (such as
[oblio-core](https://github.com/oblio-os/oblio-core)). This repository only says which released package goes into
which channel, then publishes the signed archive.

## Channels

| Channel | For |
|---|---|
| `oblio-stable` | every Oblio machine. Only stable versions, each one approved |
| `oblio-dev` | the old name of `oblio-stable` (a link to it), for machines that haven't updated since Oblio 0.4 |
| `oblio-testing` | nothing: it's empty, and nothing goes in |

The newest work, before it's stable, is somewhere else, with another key:
[oblio-next](https://github.com/oblio-os/oblio-next). Nothing gets from there to here by itself.

Each channel is a file in `channels/`, one package per line:

```
SOURCE VERSION FILE SHA256
oblio-core 0.1 oblio-update_0.1_all.deb 69c9dae2...
```

The file is taken from the GitHub release `vVERSION` of `oblio-os/SOURCE`, and must match its SHA256. Each
release lists its lines in its notes, ready to paste.

- **Add a release:** paste its lines into `channels/oblio-stable`, replacing the older version of each package.

## Installer files

The archive also vouches for the installer's releases. `installers` lists their files, one per line, in the same
form: `oblio-installer VERSION FILE SHA256` (each installer release lists its lines in its notes). Each file is
downloaded from that release and must match its checksum; then `installer/SHA256SUMS` and its signature
`installer/SHA256SUMS.sign` are published next to the channels. How a user checks a download:
[oblio-installer's README](https://github.com/oblio-os/oblio-installer#readme).

## What happens on a change

- **Pull request:** the archive is built and signed with a throwaway key, checked the way apt reads it, then
  broken on purpose to prove the check refuses it (`tools/test-archive`).
- **Push to `main`:** the archive is built, then signed with the archive key. That step waits for approval and
  only runs from `main`. Then it is checked again and published to GitHub Pages.

Run the same thing on your machine (needs Docker): `tools/in-container tools/test-archive`

## The archive key

Fingerprint `0C2D 4988 F252 36E4 9F1E  1ECD 6E4D 1AEB 58A4 B43C`, public key in `keys/`. The primary key
exists only on paper; CI holds only the signing subkey. `keys/make-key` is the tool that made it. Signing is
refused if the key expires within 6 months, so renewals reach machines in time.

## Tools

| Tool | Does |
|---|---|
| `tools/build-archive` | channel files → `public/`, unsigned |
| `tools/sign-archive` | signs `public/` with the signing subkey |
| `tools/check-archive` | reads `public/` with apt, trusting only the archive key |
| `tools/test-archive` | all of the above with a throwaway key, plus the break-it checks |
| `tools/in-container` | runs a tool in the same Debian 13 container CI uses |
| `tools/setup` | installs what the tools need, inside that container |

## License

GPL-3.0-or-later.
