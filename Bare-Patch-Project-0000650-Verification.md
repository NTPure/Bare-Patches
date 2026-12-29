# Bare Patch Project — canvas exceptions patch candidate
**29 December 2026 · JT26~ · Source-only candidate, awaiting maintainer review and build**

## Deliverable
- `0000650.patch` — plain Git unified diff; proposed destination `patches/0000650.patch`.
- Target: Bare Browser v2.3.0, [upstream main](https://github.com/BareBrowser/bare-browser/commit/4cf0cd34d67f4e7b4a75a612439c6f3454526015) at `4cf0cd34d67f4e7b4a75a612439c6f3454526015` (rechecked on 29 December).
- Pinned Chromium: `159.0.8154.112`, `320e043c27115e490236803d38a3bac84239eff5`.
- SHA-256 of the patch: `a6870be08deb7d37b241cdee8d8bde48ff61b6b42cea2330c017701f4008d7c2`.
- 25 files: 3 production Java/C++ files, 1 existing Java test file and 21 resource variants. 6 new strings per resource variant, using the existing Android settings theme and English plus the 20 supported locale files. Translations are candidate translations, not human-reviewed.

## Implementation
1. Always show the existing canvas exceptions category in Bare Guard, including when empty or the global canvas block switch is off. Add a visible “Add website” action. Keep the existing tap-to-remove action. Refresh when settings are reopened or the list changes.
2. Use a themed address-entry dialog and a separate confirmation that states the actual canonical site and scope. Native validation requires explicit HTTP(S), a nonempty host, valid GURL and no credentials, wildcards, backslashes or embedded whitespace/control characters. It rejects empty/malformed or unsupported inputs. Paths, query strings and fragments are never stored. Native SchemefulSite is the sole normalization mechanism; subdomains and ports can share the exception, and HTTP and HTTPS are separate.
3. JNI uses the supplied Profile and revalidates the exact canonical key prior to calling existing SetAllowed. No regular-profile substitution, new storage, network request, renderer changes, forced reload or changes to the global switch. The existing regular SettingsActivity obtains getLastUsedRegularProfile; its FragmentDependencyProvider passes that profile to Settings fragments. Incognito page-menu exceptions continue to belong to the off-the-record profile only. No incognito Settings route has been added.
4. Add two mocked Java bridge tests for native normalization forwarding and confirmed additions using the supplied profile. They are not native normalization or Android runtime tests.

## Verification completed
- Original supplied archive ZIP CRC and all 524 upstream patch blob hashes matched (prior technical review). Current main commit was rechecked and is unchanged.
- Retrieved the original Chromium channel_constants.xml and relevant API headers from the pinned revision, applied the relevant existing patch segments in chronological order, and verified **all 25** affected baseline file Git blob hashes against the final existing Bare patch index hashes.
- Generated one new patch; no previous patch or build configuration modified.
- `git diff --check`, `git apply --check --index`, indexed forward application, byte-identical regenerated diff, indexed reverse application, clean baseline after reversing: PASS on an isolated reconstructed affected-file worktree.
- Parsed 21 XML resource files; each contains the six unique expected new keys, correct canonical-site formatting placeholder, and nonempty strings: PASS (XML/source check, not AAPT compilation).
- Checked new Java/JNI method signatures and Chromium pinned GURL/UTF conversion/whitespace APIs against source. The existing SetAllowed, IsAllowed, regular/incognito storage, global switch, page-menu JNI, blocking and remove paths remain unchanged. These are source checks, not generated JNI or runtime validation.

## Maintainer application and device verification
Follow upstream [docs/patches.md](https://github.com/BareBrowser/bare-browser/blob/4cf0cd34d67f4e7b4a75a612439c6f3454526015/docs/patches.md). Confirm next patch number is still free. Copy the patch into the Bare patches directory; apply the full ordered series using the pinned clean Chromium checkout and upstream build procedure. If the original 524 patches are already applied/staged, check then apply only the new patch:

```sh
git apply --check --index /path/to/0000650.patch
git apply --index /path/to/0000650.patch
```

Build and test in the existing Bare environment. Test at minimum:
- Empty exception list stays visible when blocking is on/off. Add, cancel at either dialog, remove, leave and return to settings; changes persist and refresh as intended.
- Add `https://sub.example.com:8443/path?q=1`; confirmation should display `https://example.com`, and only that key persists. Duplicate canonical keys do not create a second row. HTTP remains a separate key.
- Verify case-insensitive explicit schemes, multi-part suffixes, IPv4/IPv6, localhost, IDN/punycode and ports with Chromium's actual site semantics. Verify rejection of an empty entry, bare hostname, file/data/chrome schemes, missing authority, credentials, raw or encoded host wildcard, backslashes, and embedded whitespace/control characters.
- Confirm current pages are not proactively reloaded, newly loaded or reloaded excepted pages can read the canvas, other pages stay protected, and existing page-menu allow/remove still works.
- Toggle global protection off and back on; preserve all exceptions. Check regular and incognito sessions using the same site and different choices, then close every incognito tab/session; its exceptions must disappear without altering regular exceptions.
- Verify dialogs/keyboard, list layout, light/dark modes, and RTL/long-label translations; verify Android resources and test compilation and run existing relevant tests, including the two new mocked tests. Review translations with fluent speakers where available.

## Limitations and gate
The complete Chromium checkout, full patch-series application, Android compilation, AAPT, generated JNI, native normalization tests, Java test execution, and on-device behavior have **not** been completed here. The patch needs the maintainer's normal build and runtime verification. No independently implemented or simulated origin normalizer was used to assert native correctness. No GitHub upload, fork, PR, build or release made. No NTPure or PureTray changes.

Original workflow and technical-review document preserved. This is a review-ready source candidate, not a tested browser build.
