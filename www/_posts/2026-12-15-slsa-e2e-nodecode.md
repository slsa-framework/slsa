---
title: "SLSA End-to-End: Build Provenance for a Single-Binary CLI Release"
author: "Thomas de Vos (Foresight Labs)"
is_guest_post: true
ai_assisted: "Claude (Anthropic)"
excerpt: "How Nodecode, an MIT-licensed agent runtime shipped as one binary for Linux, macOS and Windows, attests every release archive with SLSA build provenance and how a user verifies one with gh attestation verify."
---

[Nodecode](https://nodecode.ai) is an MIT-licensed agent runtime that ships as a
single binary for Linux, macOS and Windows. Its releases are built, signed and
published by a GitHub Actions workflow, and from 0.1.24 on every archive it
publishes carries a signed SLSA build provenance attestation that any user can
check with one command. This post walks the pipeline stage by stage - source,
build, verification, publication and use - and names the parts that are still
missing.

The repository is [nodecode-ai/nodecode](https://github.com/nodecode-ai/nodecode)
and the whole release pipeline is one file,
[`.github/workflows/release.yml`](https://github.com/nodecode-ai/nodecode/blob/main/.github/workflows/release.yml).

## Source

A release is a commit on `main`. The workflow's first job runs
[`tools/release/release-check.sh`](https://github.com/nodecode-ai/nodecode/blob/main/tools/release/release-check.sh),
which reads the tag that started the run, finds the version declared in
`nodecode.asd`, and refuses the run when the two disagree or when the commit is
not one `main` carries. It then prints the commit's nine-digit label, which
every archive name carries.

Nightly releases skip the tag check: they build `main`'s newest commit with a
green CI run. A manual dispatch can only rehearse or publish a nightly; it can
never publish a stable release.

## Build

Four build jobs run from the commit the check named, one per platform:

| Archive | Where it is built |
| --- | --- |
| `nodecode-<label>-x86_64-linux.tar.gz` | Linux, then an upgrade test |
| `nodecode-<label>-arm64-darwin.tar.gz` | Apple Silicon Mac |
| `nodecode-<label>-x86_64-darwin.tar.gz` | Intel Mac |
| `nodecode-<label>-x86_64-windows.zip` (and a `.tar.zst` beside it) | Windows, signed |

The Linux job does more than pack a tarball: it runs
[`tools/qa/upgrade-proof.py`](https://github.com/nodecode-ai/nodecode/blob/main/tools/qa/upgrade-proof.py),
which installs the release stable names today, starts a gateway on it, upgrades
it to the new build and runs a turn in a shell of the new build. A release that
breaks a running install fails before anything is published.

The Windows job signs `nodecode.exe` and its launcher with Azure Artifact
Signing. No signing key is stored: Azure trusts the job's GitHub OIDC token, so
that job takes the `release` environment for its identity alone. A fifth job
checks every Lean proof under `proofs/`.

The runners are self-hosted, on machines we own. Keep that in mind for the
level discussion below.

## Verification

Verification starts inside the pipeline, at the publish job. Its permissions are
narrow on purpose:

```yaml
permissions:
  contents: write
  id-token: write
  attestations: write
```

After the four build artifacts are downloaded into one folder, one step attests
them before anything ships:

```yaml
- name: Attest the release archives (actions/attest)
  if: needs.check.outputs.mode != 'rehearse'
  uses: actions/attest@v4
  with:
    subject-path: |
      ${{ runner.temp }}/dist/nodecode-*.tar.gz
      ${{ runner.temp }}/dist/nodecode-*.tar.zst
      ${{ runner.temp }}/dist/nodecode-*.zip
```

`actions/attest` with no predicate inputs generates a
[SLSA build provenance](/spec/v1.0/provenance) predicate: one
in-toto statement per file, binding the file's sha256 to this workflow, this
commit and this run, signed through Sigstore with a short-lived certificate
minted from the job's OIDC identity. The attestation is stored in GitHub's
attestations API for the repository; nothing is written beside the download.

Two details the globs encode: the Windows `.tar.zst` is not built for every
release, and a glob that matches nothing is allowed - a literal path that is
missing fails. And a rehearsal run builds and checks but publishes nothing, so
it attests nothing either.

## Publication

The publish job runs `tools/release/release-publish.sh`, which reads the mode the
check job wrote. It checks every archive and every credential first, then moves
the pointers: `stable` for a tag, `nightly` for a nightly. A tag's publish also
moves every nightly pointer that names a commit the tag carries, so nightly is
never behind stable. The archives and their `.sha256` sidecars go to storage
behind `nodecode.ai/dl`, in front of which sits a CDN.

The publish job is the only job that sees the publishing secrets, and the
`release` environment hands them only to a `v*` tag or to `main`. A pull
request runs the build jobs at most - the point of the trust boundary is that
nothing in a pull request can reach the publish job's secrets.

## Use

The installer is one line:

```sh
curl -fsSL https://nodecode.ai/install.sh | sh
```

It reads the channel, downloads the archive, checks its sha256 against the
sidecar, lays it out beside any older version and points `current` at it. That
proves the file is the one the channel points at. Proving who built it is one
command more, on a file downloaded by hand:

```sh
gh attestation verify nodecode-4512b74b2-x86_64-linux.tar.gz --repo nodecode-ai/nodecode
```

It prints the file's name and sha256, the workflow, commit and event the
attestation names, and `Verification succeeded!` - or exits non-zero when the
bytes are not the ones the workflow attested. The command is documented on the
[install page](https://nodecode.ai/docs/install#verify-the-download), and says
in the same breath that releases up to 0.1.23 carry only the `.sha256` file.

## What the attestation does, and does not, claim

It claims the digest came out of a named workflow at a named commit, and that
the identity that signed it was this repository's. It does not claim the build
ran on GitHub's own servers: our builds run on self-hosted runners, on
machines we own and patch. A self-hosted runner can be tampered with by whoever
controls it, so the honest reading is a provenance of record - this commit,
this workflow, this digest - not an isolation guarantee to the letter of SLSA
Build L3.

What would close the gap: moving the build jobs onto GitHub-hosted runners,
which would also make the four archives attested by the builder that built
them, instead of by the publish job hashing files the build jobs handed it.
Attestations present at build time, an SBOM alongside the archives and a
verification step for dependencies' own VSAs are the next steps we are
working on.

If you are a small project shipping prebuilt binaries, the pipeline above is a
few dozen lines of workflow: two permissions, one step, one command in your
install docs. It is the smallest step we know that takes a download from "the
sha256 matched" to "the commit and the workflow this came from are signed".
