# Android release operations

## Scope and authority

- `dev` is the integration, snapshot, beta, and pre-promotion-smoke
  authority. Ordinary feature and product pull requests target `dev`.
- `master` is the sole stable Release Please, production build/signing,
  evidence, non-publishing proof, and publication authority.
- `release-roles.json` is the source-controlled branch-role authority; workflow
  literals and generated metadata are checked against these two roles.
- Release Please uses the repository `RELEASE_PLEASE_TOKEN` for its draft
  release, tag, and pull-request operations.
- The `android-release` environment is used by stable build, signing, public
  probe, and the non-publishing release proof. The stable publication mutation
  job alone uses the separate `android-publication` environment.
- `android-publication` is an expected environment name in source, not proof of
  protection. The operator reports that it has been separately configured and
  read back as master-only, with reviewer Nickolay Mamonov, self-review allowed,
  and administrator bypass disabled. This configuration is external to source;
  independently read it back before use. A missing or misconfigured environment
  is not a protective approval gate. Source does not establish or enforce the
  reviewer or self-review policy.
- No backend, VPS, Nginx, certificate, Google Play, device, or USB operation
  is part of Android publication.

## Promotion and release authority

The source-controlled branch roles remain:

1. **`dev` integration:** feature work, normal CI, signed snapshots, beta use,
   and integration work remain on `dev`. A snapshot is admitted only for a
   successful push whose exact ref is `refs/heads/dev`.
2. **Reviewed promotion:** a normal reviewed promotion selects an exact
   `dev` candidate for `master`. The completed historical MEE3-63/MEE3-64
   migration is not repeated. Preserve master-owned Release Please metadata
   and changelog history during promotion; do not copy stale dev version state
   over it.
3. **`master` stable release:** only the exact reviewed commit present on
   `master` can enter stable Release Please, production build/signing,
   evidence, proof, or later publication. A commit that exists only on `dev`
   remains ineligible for every stable path.

Promotion alone is not the normal Release Please version change or release
authorization. Keep master at its existing version and history until Release
Please generates and its normal reviewed version change reaches `master`.
Release Please is configured to produce drafts and target `master`; the planned
next version/code are `1.2.0`/`1002000`, generated through the normal Release
Please and Android version process, not manually by promotion. A source merge
or version change does not itself authorize proof execution, functional
acceptance, or publication.

## Manually starting the stable release workflow

The existing Android release workflow supports a manual, inputs-free dispatch
from `master`:

```text
gh workflow run release.yml --ref master
```

Check for an active push-triggered producer run for the intended release before
dispatching, and keep one active producer attempt per intended release. The
dispatch runs the same Release Please action and canonical release resolver as
a `master` push. Repository state can lead it to update the Release Please
pull request, materialize an eligible empty draft and continue through the
stable producer, or finish as a safe no-op. The job-level admission condition
permits only `master` pushes and `master` manual dispatches; selecting another
branch or ref skips the release job before checkout or credentialed steps.

A manual dispatch can reach the protected `android-publication` environment.
It does not grant publication approval: use the existing exact-artifact,
functional-acceptance, and separate operator-approval requirements below
before approving that environment.

## Exact protected inventory

Repository secrets:

- `RELEASE_PLEASE_TOKEN` — Release Please and all draft visibility, upload,
  remote verification, and final publication API calls.
- `GOOGLE_SERVICES_JSON` — raw Firebase configuration for the stable build.

The `android-release` environment contains:

- Secret `RELEASE_KEYSTORE_BASE64`.
- Secret `RELEASE_KEYSTORE_PASSWORD`.
- Secret `RELEASE_KEY_PASSWORD`.
- Non-secret `RELEASE_CERTIFICATE_SHA256`.
- Non-secret `BASE_URL_RELEASE`, exactly
  `https://api.whysoezzy.online`.

The stable publication mutation uses the `android-publication` environment for
its existing release API token access and final upload/publish operations. No
environment, secret, or variable is created or migrated by this source change.
The stable publication workflow gives signing secrets only to the isolated
`stable-sign` job. Its build, evidence, public-probe, and publication jobs do
not reference signing material. The dispatch-only `Android release proof`
workflow has a separate signer boundary: only `proof-sign` receives the
production keystore and passwords. In that workflow, `proof-build` receives
Firebase configuration and release URL/certificate variables, while
`proof-evidence`, `proof-public-probe`, and `proof-report` receive no signing
material. The credential audit must verify both boundaries and must not print
secret values. Its `protected-producer` job runs only on a successful `master`
push, has contents-read permission, and emits no signing or release
credentials. The proof workflow has no release API token and cannot create,
mutate, publish, or upload a GitHub Release.

## Release networking

Release Gradle inputs and generated metadata accept only the byte-for-byte
origin `https://api.whysoezzy.online`. Generated
`network_security_config.xml`:

- trusts Android system CAs;
- denies cleartext traffic;
- matches only `api.whysoezzy.online`;
- contains no pin elements.

Debug and snapshot variants keep their local configuration. `:core:network`
continues to expose the existing `BuildConfig.BASE_URL` boundary; no API,
repository, domain, presentation, or UX contract changes are allowed.

## Public installer and protected evidence

The public GitHub Release projection contains exactly one project-uploaded asset:
`Meet.apk`. GitHub's generated source ZIP and tarball links are platform links,
not project-uploaded release assets.

The protected Actions artifact `android-release-evidence-${tag}` remains the
complete auditor chain. It contains the canonical `Meet.apk`, the signed AAB,
optional mapping/native-symbol outputs, authority, manifest, checksums,
candidate, attestation index, and every individual attestation. The AAB and
evidence files never cross the public upload boundary. The credential audit's
separate `credential-audit-evidence` artifact contains only the protected
master producer run identity.

Release notes preserve Release Please's text and add one deterministic
`meet-android-verification` section with the version/code, `Meet.apk` SHA-256,
and expected RSA-4096 certificate fingerprint.

## Ordered publication

After the normal Release Please version change is on `master`, the exact-version
stable producer and the separately authorized non-publishing proof may run in
either order or in parallel. The workflows do not automatically enforce the
combined release-acceptance policy: `stable-mutate` is gated by the producer's
evidence and public probe, not by the separate proof run or functional APK
acceptance. Do not approve the `android-publication` environment until all of
the following are satisfied:

- the exact-SHA non-publishing proof completes successfully with every required
  job successful and non-skipped;
- the exact signed `Meet.apk` intended for public release, from the stable
  producer, is accepted for the single functional/native Mapbox smoke and the
  other release gates, including
  authentication, push, catalog, and cleanup requirements; and
- a separate operator approves publication of that same APK digest, source SHA,
  producer workflow/run ID, and run attempt.

The proof artifact is not a substitute for the producer APK and cannot transfer
its proof result to different APK bytes. Withhold publication approval unless
the proof, exact producer artifact, functional acceptance, cleanup, and other
release criteria are all satisfied.

1. Release Please creates the intended draft and stable build verifies the
   tag, source commit, version, exact HTTPS origin, and empty draft.
2. Stable build provisions raw `GOOGLE_SERVICES_JSON` only for the build,
   removes the temporary file, validates release inputs, runs the relevant
   lint/tests, and produces unsigned APK/AAB artifacts.
3. Isolated `stable-sign` signs the APK and AAB with the existing `meet-release`
   RSA-4096 identity, verifies the certificate fingerprint, and removes signing
   files before the job ends.
4. Stable evidence verifies package/version/non-debuggable state, APK/AAB
   identity, checksums, manifests, optional mapping or native symbols, and
   exhaustive GitHub attestations.
5. The protected public probe requires
   `https://api.whysoezzy.online/meetings` to return HTTPS 200 with bounded
   valid JSON and `/actuator` to return HTTPS 404. It uses the standard
   operating-system/Python TLS verifier, rejects redirects and transport/TLS
   errors, and never logs response bodies.
6. The protected mutation job checks out the reviewed tooling revision, reads
   the protected evidence, revalidates the immutable empty draft, verifies the
   local `Meet.apk`, and performs one upload POST for that literal name.
   It then validates the returned positive asset ID, downloads by that ID
   through the bounded direct-200/one-302 transport, and independently verifies
   bytes, Android identity, signer, and attestation.
7. The final mutation is one non-retried PATCH carrying the captured release
   name, tag, source, prerelease state, rendered body, and `draft=false`.
   Read-only checks prove the exact public state afterward; no mutation follows.
   A failed upload may leave an unpublished draft containing `Meet.apk`, and a
   rerun fails empty-draft admission rather than deleting or replacing it.

The release concurrency lane uses `cancel-in-progress: false`. Operators must
not manually mutate the draft, its assets, body, or tag from protected mutation
admission through final verification. GitHub exposes no supported transaction
that atomically binds those values to the final PATCH. A mutation during the
final request is therefore an explicitly excluded operator condition: if
divergence is observed afterward, the result is indeterminate/manual
investigation, with no retry, repair, delete, or rollback request.

## Non-publishing exact release proof

After the normal reviewed promotion and Release Please version change are on
`master`, a separately authorized proof may be dispatched from `master` with
the exact application commit:

```text
gh workflow run release-proof.yml --ref master -f application_sha=<accepted-40-hex-sha>
```

`application_sha` is the commit whose Android source is built, packaged, signed,
and probed. `${{ github.sha }}` is recorded separately as the workflow/tooling
commit: it supplies the proof workflow and release scripts used to verify the
application artifact. The workflow requires the application commit to be a
lowercase 40-hex commit, checks it out exactly, and proves it is an ancestor of
the workflow commit and `origin/master`.

The five-job chain must complete successfully without skipped jobs, and the
dispatch ref must be exactly `refs/heads/master`:

1. `proof-build` enters `android-release`, validates Firebase and the exact
   production URL, then runs release metadata generation, validation, lint,
   tests, APK, and AAB builds.
2. `proof-sign` is the isolated production signer. It signs both formats,
   verifies RSA-4096 identity, requires both normalized certificate SHA-256
   values to equal
   `b643fc0e49f572d3b7202c1e28e0ded1eb50228c70ae7531a573c97c5763536f`, and
   retains only those non-secret values in `signer-fingerprints.json`.
3. `proof-evidence` verifies application identity, version, non-debuggable
   state, signer identity, checksums, and exact current-run attestations. It
   must print `release-chain verification passed`.
4. `proof-public-probe` checks out the same application commit and runs the
   fixed-origin public backend probe. It must print
   `public backend probe passed`.
5. `proof-report` rechecks the evidence chain and retains one seven-day
   artifact named
   `android-release-proof-<application_sha>-<run_attempt>`.

The retained artifact contains `release-output`, `signer-fingerprints.json`,
and `proof-run.json`. The run record includes the workflow name, workflow/tooling
SHA, application SHA, run ID, run attempt, each predecessor job conclusion,
and the report job name. The completed Actions run record supplies the final
`proof-report` conclusion; acceptance requires all five named jobs to be
successful and non-skipped.

## Credential and QA boundaries

`RELEASE_PLEASE_TOKEN` is exposed to the publication driver only as
`RELEASE_API_TOKEN` for authenticated GitHub REST control-plane requests.
`${{ github.token }}` is exposed only as `ATTESTATION_TOKEN`; the attestation
child receives it as `GH_TOKEN`. The child receives no release API token,
attestation-token variable, ambient GitHub token, cookies, or signing inputs.
The redirected asset data request uses a fresh credential-free client.

The exact-head non-production audit is run with:

```text
gh workflow run release-credential-audit.yml --ref <PR-branch> -f publication_harness=true -f expected_sha=<40-hex-PR-head>
```

Pull requests and `dev` pushes retain the static audit and QA harness
boundaries. A successful `master` push additionally runs the credential-free
`protected-producer` job, which records the exact workflow run/ref/SHA and
uploads only `credential-audit-evidence.json`; it receives no Environment,
signing, Firebase, or release credentials. QA cannot emit this protected
producer artifact.

The QA workflow checks out the requested tooling head separately from the
fixed reviewed application source commit
`1670aa6b9a415c7638c9b5b348d9ecd991b736c8`, requires both checkout HEADs and
their commit objects, and requires SHA inequality. Gradle runs only in the
application checkout with `-PreleaseCommitSha` set to that fixed commit; the
attestation policy remains bound to the requested tooling head. Temporary
keystores, passwords, Firebase configuration, and QA evidence/report artifacts
are removed or expire after seven days. QA has no release secret, production
release write permission, tag mutation, or PR mutation access.

The protected chain's local inventory includes the authority document, release
manifest, checksums, candidate, neutral attestation index, signed APK/AAB,
optional outputs when produced, and each individual attestation. The local
chain is acyclic and every attestation subject is covered exactly once. That
inventory is not the public release asset set.

## Bundletool

Stable evidence downloads one reviewed public Bundletool release and verifies
the jar before execution:

- version `1.18.3`;
- SHA-256
  `a099cfa1543f55593bc2ed16a70a7c67fe54b1747bb7301f37fdfd6d91028e29`.

These values are workflow source constants, not environment configuration.

## Verification and rollout

Run the convention/network tests, release Python tests, relevant ktlint and
unit tests, `:app:lintRelease`, `:app:assembleRelease`,
`:app:bundleRelease`, `validateReleasePublishingInputs`, and
`generateReleaseBuildMetadata`. Inspect generated XML, the merged manifest,
release metadata, checksums, and attestation references. Search active
source, workflows, tests, and docs for stale pin, device-evidence,
or alternate-credential contracts.

For a promotion candidate, run repository-local source checks and exact-head
review; preserve master-owned release metadata until normal Release Please
version generation. Do not repeat the completed historical migration. Before
publication approval, require the exact-version producer and protected proof,
the exact producer APK acceptance described below, cleanup, and all other
release criteria. Confirm package `dev.whysoezzy.meet`, generated version
name/code, non-debuggable release state, the existing RSA-4096 certificate
fingerprint
`b643fc0e49f572d3b7202c1e28e0ded1eb50228c70ae7531a573c97c5763536f`, exact
checksums, manifests, optional outputs, attestations, and production URL.

## Firebase, crash reporting, and SDK custody

Stable builds use the protected `GOOGLE_SERVICES_JSON` input and validate that
its client package is exactly `dev.whysoezzy.meet` before Gradle runs.
Snapshot builds use the protected snapshot configuration and validate
`dev.whysoezzy.meet.snapshot` before producing unsigned artifacts. Both
configurations are temporary build inputs: they are written with restrictive
permissions, are never printed or uploaded, and are removed on successful,
failed, or interrupted build exits. The checked-in
`app/google-services-ci.json` is a non-secret test fixture only and does not
stand in for either protected release input.

The application starts Koin with the complete immutable application module
collection, including the existing Crashlytics reporter binding. Debug builds
resolve `NoOpCrashReporter`; non-debug builds resolve the Firebase
Crashlytics bridge and plant its Timber tree. This verifies startup wiring only;
it does not claim that a live Firebase console has received an event.
Analytics remains the existing Firebase SDK integration. Local gates can verify
configuration and release package identity, but cannot prove production
dashboard delivery or event attribution without a separately authorized
console-side check.

Android SDK release tools are selected from one canonical SDK root and one
highest validated package. Windows uses regular `apksigner.bat` and
`apkanalyzer.bat` launchers and identity probes without requiring a POSIX
execute bit. Unix uses executable extensionless `apksigner` and `apkanalyzer`
launchers. A missing launcher, package mismatch, escape from the SDK root, or
malformed identity probe fails closed; no alternate launcher or downgrade is
permitted.

Admission cryptographically recomputes the producer and authoritative
attestation group for every indexed record and compares repository, signer
workflow, source ref, tooling SHA, run ID, and run attempt with the retained
`proof-run.json`. A complete expected policy is all-or-none: legacy, absent,
partial, mixed, or cross-run/cross-tooling group evidence is rejected before
SDK resolution. Policy-free verification remains available only for compatible
legacy chain inspection; it is not proof admission.

Device continuation is a cleanup-owned probe on an authorized API 37 Google
Play target. It checks the literal admitted APK digest before installation,
returns status `1` for a bad-digest prerequisite without installing, and
returns status `97` only for the intentional post-install failure after
uninstall and package-absence verification. Normal startup performs the same
cleanup proof. `dev.whysoezzy.meet` must be absent after every probe and after
successful execution; a cleanup query failure is itself a gate failure.

## Mapbox meeting preview

The meeting preview uses the Mapbox Maps SDK through UIKit. Stable packaging
requires the protected `MAPBOX_PUBLIC_TOKEN_RELEASE` Actions secret; optional
local/debug configuration uses `MAPBOX_PUBLIC_TOKEN_DEBUG`. These must be
dedicated public `pk.` read tokens and are extractable from application binaries.
Start with verified public map-read scopes (`styles:read` and `fonts:read`) and
separately verify Streets and its resources before distribution. Never provision
an `sk.` token, commit a token, or print a token or authenticated resource URL.
Blank debug configuration intentionally renders the address fallback.

The card uses SDK `Snapshotter`, not an embedded `MapView`, Maps Compose,
`TextureView`, or `SurfaceView`. One fixed Streets-v12 request uses the meeting
coordinate, zoom 15, bearing/pitch zero, and an application-drawn exact-coordinate
pin. The bitmap is memory-only; no custom cache, offline region, prefetch, purge,
bitmap persistence or `Snapshotter.clearData` is added. A viewport below 200dp
by 96dp does not construct a snapshot request. SDK resources may be unavailable
offline; the address, independent geo action and credits remain usable.

The preview requests no location permission or location-provider activation.
The pinned Mapbox logo remains visible independently of snapshot readiness;
SDK attribution is rendered in the Snapshotter image. The meeting address block
also displays a separate `Search by LocationIQ` link below the map; it links to
`https://locationiq.com` and is not a Mapbox/OSM map attribution or a claim that
any geocoded result was verified. Mapbox and OpenStreetMap links are accessible through the map information dialog during
loading and fallback states, but are not continuously visible there. Preserve
the independent geo action, privacy disclosure and generic feedback controls.
Privacy and generic feedback links are app-owned.
Feedback uses exactly `https://apps.mapbox.com/feedback/`, without meeting
coordinates, address, identifier, profile, token or backend metadata. This
source description does not claim that any external link was opened or
delivered.

Snapshotter does not supply an interactive Attribution control. The app-owned
`Настройки телеметрии Mapbox` dialog reads and changes only the Common SDK
event-collection preference via `TelemetryUtils`. Unknown and saving states
cannot initiate a write. Success requires the SDK callback and matching getter
readback. Fake-only token-free tests never mutate native telemetry. Separately
authorize initial-state read, opposite write/readback and restoration in
`finally`; failed restoration blocks distribution. Do not log or retain raw
SDK errors, reporting identifiers, tokens or telemetry events. User-facing
privacy disclosure and current collection behavior require operator assessment.
The address block explicitly states that loading the map sends the meeting
coordinates to Mapbox. This notice does not imply that disabling telemetry
also disables the map request. Production distribution still requires the
operator's privacy-policy and collection-behavior assessment.

Pinned Common 24.32.0 exposes these methods in public bytecode but annotates
them `RestrictTo(LIBRARY_GROUP_PREFIX)`. The operator approved exactly one narrow
`RestrictedApi` suppression on `MapboxTelemetryPreference`. No internal
`MapProvider`, visibility shim, reflection or broader suppression is permitted.
Re-evaluate this exception on every Maps/Common SDK upgrade.

Use only unmodified SDK ambient caching. Do not claim guaranteed offline maps,
an independently enforced TTL or a separate retention policy. Recheck applicable
Mapbox terms before release. Official Android pricing guidance explicitly counts
snapshot creation as Maps SDKs for Mobile MAU usage. Operator-managed usage,
current thresholds and billing alerts require confirmation before distribution;
a free tier is not a spending cap or authorization for paid use.

Official references checked October 15, 2026:
- https://docs.mapbox.com/android/maps/guides/pricing/
- https://docs.mapbox.com/android/maps/guides/#attribution
- https://docs.mapbox.com/android/maps/guides/#telemetry-opt-out
- https://www.mapbox.com/legal/product-terms
- https://www.mapbox.com/pricing

Local blank-token unit tests, lint and test-APK assembly are source-only evidence.
Fake-device tests, configured builds, native telemetry verification, guarded live
Snapshotter acceptance, native page/ABI/runtime-size checks, hosted CI and
integration/release require their separately authorized gates. Preserve all ABIs,
existing signing/provenance contracts and the optional GLES3 installation filter.
The README GIF remains historical illustrative artwork, not SDK runtime proof.

The historical disposable-emulator run produced only partial Snapshotter
callback/bitmap/style/pin evidence. It is not the planned functional acceptance
and is not a stable-release PASS. The completed migration and that historical
run are not to be repeated. The one planned live acceptance is one natural
Snapshotter preview on the exact signed `Meet.apk` from the stable producer,
after separate execution authorization. It must reach natural READY/nonfallback
within the production 15-second accumulated foreground deadline and satisfy
the existing style, exact-coordinate pin, dimensions, branding, privacy,
telemetry, lifecycle, and cleanup contracts. Do not retry or open another
preview in that attempt; 30 seconds is only an observation/stop window, not a
network limit.

Preserve telemetry-roundtrip applicability review and restoration/readback when
that native check is authorized; failed or unconfirmed restoration blocks
acceptance. Preserve tester/user data: do not clear data or uninstall an
existing package without specific authorization. After the approved attempt,
confirm the attempt-installed package is absent. Do not retain screenshots,
bitmaps, raw SDK/log output, coordinates, tokens, or identifying fixture data.
Recheck applicable terms before live execution. This plan claims no hard
traffic/request/byte/quota/cost cap; the historical 64-request and kernel gates
are not PASS. The VM and all VM tooling remain frozen; no new infrastructure,
provider-test plan, migration, or additional attempt is implied.
