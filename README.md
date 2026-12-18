# Metrolist Focus

Metrolist Focus is an iPhone build of [Metrolist](https://github.com/MetrolistGroup/Metrolist) with **Hide podcasts** always on. It uses Metrolist's existing filters. The setting is absent from the app and an older preference or backup cannot turn it off.

## Install and update

1. Export a Metrolist backup before replacing an existing installation. Check its version before choosing a Focus release. Start with the same or a newer upstream version.
2. Download the IPA and checksum from [Releases](https://github.com/peepo101/metrolist-focus/releases). On Windows, run `Get-FileHash -Algorithm SHA256 -LiteralPath .\Metrolist-Focus-v14.2.0-focus.1.ipa` using the downloaded filename and compare it with `SHA256SUMS.txt`.
3. With AltServer running and the iPhone connected over USB, import the IPA from **AltStore → My Apps → +**. Use the same Apple Account and choose **Keep Extensions**. If AltStore cannot update the existing app in place, keep the working app installed and capture the error before retrying.
4. Play music, confirm sign-in survives reopening, and check the podcast filter, background audio, lock-screen controls and widget. Use **Refresh All** over USB to confirm signing renewal.
5. Install newer Focus IPAs from this repository. AltStore refresh renews signing. If you added the official Metrolist AltStore source, remove it or skip its updates to keep the Focus build installed.

## Build and maintain

Use **Actions → Build Metrolist Focus IPA → Run workflow**. Leave the upstream tag empty for the latest stable release. Enable **link_only** to diagnose the device framework link without publishing. For a new Focus build of an upstream version already published here, increase **focus_revision**.

Enable **low_memory** to compile the iPhone framework without Kotlin/Native optimization. This mode can increase app size or reduce performance. Release builds in either mode require passing the iOS Simulator tests and verifying the IPA before publication.

The same workflow checks the latest stable upstream release each Monday. Already published versions skip the hosted Mac job. Each build resolves the selected tag to a commit, applies [the patch](patches/hide-podcasts.patch), runs the Home regression tests on iOS Simulator, and uses upstream's device IPA script. Any failed check blocks publication.

The weekly run skips the pinned v14.2.0 commit because its release link exhausted the 4.5 GiB heap on the free Mac runner. Later stable releases remain eligible. [Link-only diagnostic](https://github.com/peepo101/metrolist-focus/actions/runs/50394374713)

The patch makes the shared getter read-only, removes the switch and its settings ordering entry, and treats the old preference as retired so historical backups remain valid. It also checks fresh settings, old preferences, backup import, the saved Podcasts startup tab, and restored Home filtering.

If upstream changes the patched lines, reproduce the failure against the commit printed by the resolve job, reapply the same behavior in that checkout, and regenerate the patch with `git diff`. Then rerun the workflow. If publication leaves a draft, review its files in Releases before completing or deleting it. The prior release remains available while a build is repaired.

The initial patch targets upstream `v14.2.0` at `837bf3e981fe672fa0f6a0a839017936b5235d6e`. Release notes identify the exact upstream commit per build. Each release includes corresponding patched source and checksums. Metrolist is licensed under GPLv3. See the upstream license and notices in the source archive.
