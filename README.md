![OCM Lens: a fast, minimal viewer for OCM deliveries](docs/banner.png)

[![Open VSX](https://img.shields.io/open-vsx/v/everbright-it/ocmlens?label=Open%20VSX)](https://open-vsx.org/extension/everbright-it/ocmlens)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

# OCM Lens

Understand an [Open Component Model](https://ocm.software) (OCM) delivery
before you deploy it. Open a CTF archive, a component archive, or a plain
component descriptor and see what the delivery is: which component versions
it aggregates, what actually ships, whether it can be deployed without
network access, and whether digests and signatures hold. Everything runs
client-side, in your browser or your editor; files never leave your machine.

**Try it:** <https://ocm-lens.everbright-it.de/app/> (a demo delivery is one
click away). The landing page lives at <https://ocm-lens.everbright-it.de/>.
The VS Code extension is on
[Open VSX](https://open-vsx.org/extension/everbright-it/ocmlens) and the
[VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=everbright-it.ocmlens).
**OCM Lens 2.5.1 carries security fixes**, listed in the
[changelog](https://gitlab.com/everbrightit-group/sbom-lens/-/blob/main/apps/ocm-lens/CHANGELOG.md);
update if you run an older version. 1.x gets no further updates.

![OCM Lens: the delivery dashboard with component versions, transport status, reference closure, signatures and embedded SBOMs](docs/hero-dashboard.png)

## Why OCM Lens

- **An honest verdict.** The dashboard says whether a delivery is
  *self-contained*, *needs network to deploy*, or is *incomplete* because
  stored content is missing or cut short, and names the reasons.
- **The delivery in the spec's own terms.** The component reference graph
  is the navigation: roots first, any depth, component versions referenced
  twice marked as shared, cycles shown but never followed. Every artifact
  sits in one table with its access type, transport status and digest
  verdict, and Helm charts, OCI artifact sets and text get content previews.
- **Digests are checked, not displayed.** Declared blob digests are
  recomputed from the delivered bytes, down to every layer of an image,
  whether the delivery stores it flat or as one artifact set.
- **Signatures verify byte-exact with the ocm CLIs.** RSASSA-PSS and
  PKCS1-v1_5, hex or PEM encoded, over `jsonNormalisation/v4alpha3`,
  v4alpha2 and v4alpha1 from the current CLI and v3 and v2 from the legacy
  one, with a pinned or pasted public key and the browser's own WebCrypto.
  A valid signature also requires the component versions it references to
  match their recorded digests.
- **SBOMs as evidence.** Every SPDX or CycloneDX SBOM a delivery carries is
  tied to the artifact it describes (by digest, by reference, or by
  component), every image or binary without one is named, and each SBOM
  gets a fact sheet with the NTIA minimum elements and the BSI TR-03183-2
  checks.
- **Packages and what the supplier says about them.** Every package the
  SBOMs list, with the image or binary it ships in, searchable by name,
  purl or CPE. OpenVEX and CSAF documents in the delivery, or added by you,
  say what the supplier states about known vulnerabilities in them, read
  offline. No scanner and no CVE database: a package without a statement is
  not cleared.
- **A delivery acceptance report.** Export the verdict, digests, signatures,
  SBOM evidence, packages and statements as Markdown or JSON.
- **Built for transfer-medium sizes.** Large deliveries stream from disk,
  entries over 8 GiB parse, and digest checks beyond 256 MB run on demand
  instead of blocking the open.

## Get it

- **Web app:** <https://ocm-lens.everbright-it.de/app/>. Nothing to install.
- **VS Code / VSCodium:** install `everbright-it.ocmlens` from
  [Open VSX](https://open-vsx.org/extension/everbright-it/ocmlens) or the
  [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=everbright-it.ocmlens).
  It opens component descriptors and `.ctf`, `.tar` or `.tgz` deliveries,
  turns a folder or a workspace scan into one delivery, and pulls a
  component version straight from an OCI registry, offering the components
  you opened last first.

## Coming from 1.x

OCM Lens 2.x replaces 1.x (last version 0.29.6), which gets no further
updates: editors that follow the release channel move to 2.x, keys pinned
in 1.x carry over, and the web app at `/app/` is 2.x, with the former
`/beta/` address forwarding there. 2.x is rebuilt around the OCM model and
leaves some 1.x features out: the Map and Diff views, comparing two registry
versions, compliance profiles, and spec info tooltips. The Packages view
takes over from Inventory, Conflicts and Licenses for a delivery, and the
Vulnerabilities view from the VEX/CSAF overlay. One delivery is open at a
time. The
[changelog](https://gitlab.com/everbrightit-group/sbom-lens/-/blob/main/apps/ocm-lens/CHANGELOG.md)
lists every change.

## Where the code lives

OCM Lens is developed in the
[sbom-lens monorepo](https://gitlab.com/everbrightit-group/sbom-lens)
under [`apps/ocm-lens`](https://gitlab.com/everbrightit-group/sbom-lens/-/tree/main/apps/ocm-lens),
together with its sibling product
[SBOM Lens](https://sbom-lens.everbright-it.de/), a viewer for SPDX and
CycloneDX SBOMs. Both share the core (delivery walker, digests, signature
verification, the SBOM readers) and the VS Code shell; OCM Lens has its own
UI and its own version line, tagged `ocm-lens-vX.Y.Z`. A CI gate keeps the
delivery code out of the SBOM Lens bundle. Design notes:
[docs/ocm-lens-2.md](https://gitlab.com/everbrightit-group/sbom-lens/-/blob/main/docs/ocm-lens-2.md).

This repository is the product home for OCM Lens. **Bugs, ideas and
questions go to its GitHub tracker:**
<https://github.com/EverBright-IT/OCM-Lens/issues>. Code and merge requests
live in the monorepo, <https://gitlab.com/everbrightit-group/sbom-lens>, and
releases are tagged there.

## Scope and limits

Read-only by design: OCM Lens views and verifies deliveries, it does not
create, sign, or transport them, and registry access in VS Code is
pull-only. Certificate chains, trust policies and RFC 3161 time stamps are
shown, not validated; OpenPGP (GPG) and Sigstore signatures and the
deprecated `jsonNormalisation/v1` are named as not checked rather than
guessed, and a certificate is used only for its key. The browser cannot
reach registries, which answer no cross-origin requests. Archives hold up
to 10,000 entries, compressed `.tgz` is read up to 2 GiB decompressed (repack
larger ones as plain `.tar`), and links inside tars are never followed. The
full list lives in the
[design notes](https://gitlab.com/everbrightit-group/sbom-lens/-/blob/main/docs/ocm-lens-2.md).

## Security

Report vulnerabilities privately to <tech@everbright-it.de>. Policy:
[SECURITY.md](SECURITY.md).

## License

[Apache-2.0](LICENSE). OCM Lens is an independent open-source project by
[EverBright IT](https://everbright-it.de) and is not affiliated with the
Open Component Model project or the NeoNephos Foundation.
