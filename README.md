![OCM Lens: a fast, minimal viewer for OCM deliveries](docs/banner.png)

[![Open VSX](https://img.shields.io/open-vsx/v/everbright-it/ocmlens?label=Open%20VSX)](https://open-vsx.org/extension/everbright-it/ocmlens)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

# OCM Lens

A fast, minimal viewer for [Open Component Model](https://ocm.software) (OCM)
deliveries. Drop a CTF archive, a component archive, or a plain component
descriptor and see what is actually inside: components, resources, references,
the transported artifact contents, and whether digests and signatures hold.
Everything runs client-side, in your browser or your editor; files never leave
your machine.

**Try it:** <https://ocm-lens.everbright-it.de/app/> (a demo delivery is one
click away). The landing page lives at <https://ocm-lens.everbright-it.de/>.
The VS Code extension is on
[Open VSX](https://open-vsx.org/extension/everbright-it/ocmlens) and the
[VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=everbright-it.ocmlens).
**OCM Lens 2.0 is out as a pre-release** in VS Code; see
[below](#ocm-lens-20-pre-release).

![OCM Lens: the Explore view with a demo delivery loaded, showing a Helm chart resource with OCM identity, localBlob access, a verified digest, and the artifact content preview](docs/hero-explore.png)

## Why OCM Lens

- **It reads the delivery, not just the descriptor.** Common Transport Format
  archives (both index layouts) and component archives open directly; so do
  standalone component descriptors (schema v2 fully, v3alpha1 best effort,
  YAML or JSON). Component references resolve across everything you load
  into one continuous tree.
- **Artifact contents are visible.** Transported blobs are inspected in a Web
  Worker: Helm charts show their file list and Chart.yaml / values.yaml
  previews, OCI artifact sets show manifest and layer tables, text and
  JSON/YAML blobs get previews, binaries a hex head. Raw bytes never reach
  the UI thread.
- **Digests are checked, not just displayed.** `genericBlobDigest/v1` and
  `ociArtifactDigest/v1` are recomputed per resource and reported as match,
  mismatch, or unchecked. Never guessed.
- **Signatures verify in the browser.** Paste a public key or certificate and
  OCM Lens recomputes the normalised descriptor digest (`jsonNormalisation`
  v4alpha1, v3, v2) and checks the RSA signature (RSASSA-PSS and
  PKCS1-v1_5, SHA-256/512) with the browser's own WebCrypto, verified
  byte-for-byte against the real `ocm` CLI. No server involved, no upload.
  Pin a trusted key once and every signed delivery verifies on open.
- **Structural lint.** Every descriptor is checked against the spec's
  structural rules and reports warnings (`OCM_SCHEMA_*`) without refusing
  to load.
- **Embedded SBOMs join the tree.** SPDX and CycloneDX SBOMs shipped inside a
  delivery are extracted, linked to their resources, and resolved into the
  same cascade, so a release, its components, and their SBOMs read as one
  structure.
- **Vulnerability communication.** Load OpenVEX documents or CSAF 2.0
  advisories next to a delivery and see what the supplier says about known
  vulnerabilities in the shipped packages, matched by package URL and CPE.
  No scanner and no CVE database: the viewer shows what the vendor
  communicates.
- **Registry browsing (VS Code).** Pull a component version straight from an
  OCI registry and browse it like a local delivery, SBOMs, digest verdicts,
  and signatures included. Unresolved component references offer a
  fetch-from-registry button prefilled from the descriptor's repository
  contexts; private registries take a per-host token kept in VS Code secret
  storage. Comparing two versions of a component is one command: both are
  pulled into one panel and the diff view opens on them. Pull-only, like
  everything else here.
- **Analysis included.** Cross-delivery inventory, version conflicts, and a
  release-to-release diff that also sees content changes (same version,
  different digest). Quality reports run on declarative compliance profiles,
  with an "OCM component essentials" preset built in. When an embedded SBOM
  lists file checksums, *Check delivery* compares the files you were
  actually delivered against them: match, mismatch, missing, or
  unverifiable, plus extras the SBOM never mentioned.

## Get it

- **Web app:** <https://ocm-lens.everbright-it.de/app/>. Nothing to install.
- **VS Code / VSCodium:** install `everbright-it.ocmlens` from
  [Open VSX](https://open-vsx.org/extension/everbright-it/ocmlens) or the
  [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=everbright-it.ocmlens).
  It opens `component-descriptor.yaml` files and `.ctf` / component-archive
  tars, scans the workspace for deliveries, and pulls component versions
  straight from OCI registries.

## OCM Lens 2.0 (pre-release)

OCM Lens is rebuilt as an OCM-native delivery explorer. Instead of mapping a
delivery onto an SBOM document viewer, 2.0 shows it in the spec's own terms:
a dashboard that answers what is in the bundle and whether it can be
deployed without network access, the component reference graph as
navigation, every artifact of the delivery in one table, and a Verify view
with digest and signature checks plus an exportable delivery acceptance
report. It reads deliveries the way the ocm CLI writes them, including
air-gap transfers that store images and charts by value, and calls a
delivery incomplete when a stored image lost a layer on the way.

Since 2.1 it also checks the SBOMs a delivery carries: which SBOM describes
which image or binary (by digest, by reference, or by component, each
named for what actually matched), which software ships without one, and
how complete each SBOM is (NTIA minimum elements, BSI TR-03183 as an
approximation). The acceptance report carries the same evidence. A demo
delivery shows every case.

Since 2.2 it lists the packages those SBOMs name, each with the image or
binary it ships in. Ask whether a package is in the delivery by name, purl
or CPE, and the answer also names what could not be searched (an image
without an SBOM, say). License identifiers are counted, versions that
differ between artifacts are listed, and the list exports as CSV or JSON.

Since 2.3 it shows what the supplier states about known vulnerabilities in
those packages: OpenVEX and CSAF 2.0 documents the delivery carries, or that
you add, matched to the packages by purl, CPE and file hash. It reads them
offline: a document the delivery only points to is named, never fetched,
and a package without a statement is called that, never cleared. The
acceptance report and the package exports carry the statements.

Since 2.4 the SBOM fact sheets follow the BSI TR-03183-2 checks of SBOM Lens
0.30.0: the dependencies, their completeness and the distribution licence
gate on the primary component the SBOM describes, and the SBOM must carry no
vulnerability information. A fact sheet says why a primary component is
missing, an SPDX 3 SBOM shaped as the TR prints it is bound by its own
primary component, and a VEX product hash also matches the hash of the form
a package is delivered in. 2.4.1 bounds the lists the shared reader takes
from an SBOM's cryptographic assets, and the CSV export of the package list
quotes a package name a spreadsheet would compute. 2.4.2 opens again in the
browser and in VS Code, where 2.4.1 stayed blank. 2.4.3 counts the supplier a
CycloneDX SBOM names in its metadata for the component it describes, when
that component names none, and bounds the property lists the shared reader
takes from an SBOM.

2.3.1 to 2.3.5 are security releases. A valid signature also requires the
component versions it references to match their recorded digests, a
malformed key no longer hangs Verify, and a stored image, chart or artifact
set matches only when every blob below its manifest matches, recognised by
its bytes and also in deliveries larger than the in-memory budget. A digest
mismatch shows on the dashboard. Since 2.3.4, unpacking a delivery has a
budget for what comes out, a check started for one delivery never lands on
another, registry answers in VS Code are limited and checked, and CSAF
documents and VEX matching are bounded and say when they stopped.

**OCM Lens 2.x is on the pre-release channel of the VS Code extension.** Open OCM
Lens in the Extensions view and choose *Switch to Pre-Release Version*. The
release channel and the hosted web app stay on 1.x (the feature list above)
until 2.x goes stable. The Packages view takes over from the 1.x Inventory,
Conflicts and Licenses views, and the Vulnerabilities tab brings back the
VEX/CSAF overlay; 2.x still leaves out the Map and Diff views, custom
compliance profiles, and comparing two registry versions. The delivery diff
comes next. The
[changelog](https://gitlab.com/everbrightit-group/sbom-lens/-/blob/main/apps/ocm-lens/CHANGELOG.md)
lists every change. Note for Open VSX users: Open VSX lists the newest 2.x
pre-release as its newest version, and editors that ignore the pre-release
flag may install it directly.

2.0 lives in the monorepo under
[`apps/ocm-lens`](https://gitlab.com/everbrightit-group/sbom-lens/-/tree/main/apps/ocm-lens)
and versions independently on its own 2.x line. Design notes:
[docs/ocm-lens-2.md](https://gitlab.com/everbrightit-group/sbom-lens/-/blob/main/docs/ocm-lens-2.md).

## Where the code lives

OCM Lens is developed in the
[sbom-lens monorepo](https://gitlab.com/everbrightit-group/sbom-lens)
together with its sibling product
[SBOM Lens](https://sbom-lens.everbright-it.de/), an SPDX viewer. OCM Lens
1.x shares the viewer engine, the web UI, and the VS Code shell with SBOM
Lens and released in lockstep with it (0.x versions). OCM Lens 2.x keeps the
shared core (delivery walker, digests, signature verification) and the VS
Code shell but has its own UI and its own version line, tagged
`ocm-lens-vX.Y.Z`. A CI gate keeps each product's bundle free of the other
product's code.

This repository is the product home for OCM Lens. **Bugs, ideas and
questions go to its GitHub tracker:**
<https://github.com/EverBright-IT/OCM-Lens/issues>. Code and merge requests
live in the monorepo, <https://gitlab.com/everbrightit-group/sbom-lens>, and
releases are tagged there. Changelogs: 2.x in
[apps/ocm-lens/CHANGELOG.md](https://gitlab.com/everbrightit-group/sbom-lens/-/blob/main/apps/ocm-lens/CHANGELOG.md),
1.x in the shared
[CHANGELOG.md](https://gitlab.com/everbrightit-group/sbom-lens/-/blob/main/CHANGELOG.md).

## Scope and limits

Read-only by design: OCM Lens views and verifies deliveries, it does not
create, sign, or transport them. Signature verification covers RSASSA-PSS and
PKCS1-v1_5 with SHA-256/512; certificate chains, timestamping, and
`jsonNormalisation/v1` are out of scope and reported as unverifiable rather
than guessed. Plain `.tar` deliveries stream from disk, so multi-GB release
bundles open, in the browser and in VS Code; blobs over 64 MB are indexed
without a content preview (their digest verdict still runs), compressed
`.tgz` is capped at 2 GiB decompressed. The full list, stated plainly, lives in
[docs/ocm.md](https://gitlab.com/everbrightit-group/sbom-lens/-/blob/main/docs/ocm.md).

## Security

Report vulnerabilities privately to <tech@everbright-it.de>. Policy:
[SECURITY.md](SECURITY.md).

## License

[Apache-2.0](LICENSE). OCM Lens is an independent open-source project by
[EverBright IT](https://everbright-it.de) and is not affiliated with the
Open Component Model project or the NeoNephos Foundation.
