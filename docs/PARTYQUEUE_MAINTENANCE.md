# SmartTube PartyQueue maintenance guide

This fork tracks `yuliskov/SmartTube` and keeps the PartyQueue REST API, playback events, settings, signing and update channel as a small patch series.

## Current baseline

- Upstream remote: `https://github.com/yuliskov/SmartTube.git`
- Fork: `https://github.com/domhit/SmartTube.git`
- Maintained PartyQueue branch: `partyqueue-api`
- Current tested SmartTube base: `32.97`
- Current source `versionCode`: `2488`
- Current PartyQueue integration version: `v1.1.0`
- Last hardware-tested release: `partyqueue-32.97-v1.1.0`
- Update channel: `partyqueue-latest`
- Downloader code: `7029871`
- Tag format: `partyqueue-<smarttube-version>-v<partyqueue-version>`

## Branch model

- `upstream/master` is the official SmartTube source.
- `origin/partyqueue-api` is the maintained and hardware-tested PartyQueue fork.
- `origin/update/partyqueue-<version>` is temporary and exists only while porting a new SmartTube upstream version.
- The fork intentionally has no `origin/master` branch.

## Update channel

PartyQueue uses one permanent update channel:

- Moving tag: `partyqueue-latest`
- Downloader code: `7029871`
- Permanent APK: `https://github.com/domhit/SmartTube/releases/download/partyqueue-latest/SmartTube_PartyQueue_latest.apk`
- Update manifest: `https://github.com/domhit/SmartTube/releases/download/partyqueue-latest/smarttube_partyqueue.json`

All new installations and all migrated devices use this channel. The APK is still built from SmartTube's `stbeta` flavor; "Release" means a tested PartyQueue integration, not the official SmartTube Stable flavor.

## Before updating from upstream

```bash
git status
git fetch upstream --tags
git submodule update --init --recursive
git show upstream/master:smarttubetv/build.gradle | grep -E "versionCode|versionName"
```

The working tree must be clean. Record the current PartyQueue baseline and create a safety tag when appropriate.

## Future SmartTube upstream update workflow

1. Start from the tested PartyQueue branch:

```bash
git switch partyqueue-api
git pull
git status
```

2. Fetch official SmartTube and determine the new version:

```bash
git fetch upstream --tags
git show upstream/master:smarttubetv/build.gradle | grep -E "versionCode|versionName"
```

3. Create a temporary update branch **from `partyqueue-api`**:

```bash
git switch -c update/partyqueue-<new-smarttube-version>
git push -u origin update/partyqueue-<new-smarttube-version>
```

4. Merge the official upstream branch:

```bash
git merge upstream/master
```

5. Resolve conflicts by keeping current upstream playback changes and reapplying/preserving the PartyQueue REST API, playback events, PartyQueue settings, `domhit/SmartTube` update URLs, signing and release workflow. Never blindly choose `ours` or `theirs` for playback-controller conflicts.

6. Synchronize submodules after resolving the merge:

```bash
git submodule sync --recursive
git submodule update --init --recursive
```

7. Push the update branch and require a green signed `StbetaRelease` GitHub Actions build.

8. When the port is ready, publish the intended PartyQueue release tag and test the upgrade from the preceding installed PartyQueue build through SmartTube's built-in updater. Do not replace the installed app manually for this migration test.

9. Hardware validate REST, queue control and PartyQueue Events. At minimum verify `video_started`, `user_skip`, `sponsorblock_skip`, settings persistence, HTTP 200 connection test, and a normal playback transition.
    
10. After successful hardware validation, merge `update/partyqueue-<version>` into `partyqueue-api`. Prefer a fast-forward merge when possible.

11. Update this maintenance document with the tested SmartTube version, Android `versionCode`, PartyQueue integration version, release tag and hardware validation results. Commit and push the maintained branch. Require a green GitHub Actions build before deleting the temporary update branch locally and remotely.

Historical PartyQueue implementation checkpoints are preserved through release tags and Git commit history rather than permanent feature/port branches.

## Hardware-tested release history

### SmartTube 32.85 / PartyQueue v1.0.1

- Android versionCode: `2476`
- Release: `partyqueue-32.85-v1.0.1`
- In-app update from versionCode 2475 successful.
- PartyQueue REST API and playback events functional.

### SmartTube 32.86 / PartyQueue v1.0.2

- Android versionCode: `2477`
- Release: `partyqueue-32.86-v1.0.2`
- In-app update from versionCode 2476 successful.
- Connection test: HTTP 200.
- REST control and playback events verified.
- JSON parsing error traced to an outdated update channel returning an incompatible   response. The active PartyQueue update channel is `partyqueue-latest`. In-app updates to 32.86 and 32.97 subsequently succeeded.
  
### SmartTube 32.97 / PartyQueue v1.0.2

- Android versionCode: `2487`
- Release: `partyqueue-32.97-v1.0.2`
- In-app update from SmartTube 32.86 successful.
- REST API and playback events verified.
- GitHub Actions signed StbetaRelease build successful.
- PartyQueue integration version unchanged.

### SmartTube 32.97 / PartyQueue v1.1.0

- Android versionCode: `2488`
- Release: `partyqueue-32.97-v1.1.0`
- Update channel: `partyqueue-latest`

#### New features

- PR #6423: Improved Android MediaSession metadata with video title, channel and artwork.
- PR #6525: SponsorBlock polling every 250 ms with playback-speed-aware lookahead.
- PR #6615: Optional modern UI with floating navigation, hero previews, redesigned search, channel pages, Shorts and player controls.
- PR #6613: Not integrated separately; metadata refresh is already handled by PR #6423.

### Release policy

A successful build alone does not qualify a release as hardware-tested.

The maintained `partyqueue-api` branch is updated only after successful in-app migration and PartyQueue functionality testing.

## Mandatory validation

- GitHub Actions `StbetaRelease` build is green.
- APK is signed with the existing PartyQueue key.
- REST: playback state, queue, play, pause, seek and next.
- Events: `video_started`, `video_ended`, `user_skip`, `sponsorblock_skip`, and a fresh `session_id` after app restart.
- PartyQueue settings persist and connection test returns HTTP 200.
- Beta and stable `update_urls.xml` still point to `domhit/SmartTube`.
- Release contains `smarttube_partyqueue.json` and `SmartTube_PartyQueue_latest.apk`.
- In-app update from the preceding PartyQueue release succeeds and preserves settings.

## Versioning and releases

Every update release needs a strictly higher Android `versionCode` than the preceding published release.

`versionName` follows upstream SmartTube.

The PartyQueue integration version is maintained independently of the SmartTube version. It is increased only when the PartyQueue REST API, playback events, settings or other PartyQueue-specific functionality changes.

An upstream-only SmartTube update retains the existing PartyQueue integration version.

Example: `partyqueue-32.97-v1.0.2`

The release tag therefore identifies both the SmartTube core version and the PartyQueue integration version.

```bash
git tag -a partyqueue-<smarttube-version>-v<partyqueue-version> -m "SmartTube <smarttube-version> PartyQueue <partyqueue-version>"
git push origin partyqueue-<smarttube-version>-v<partyqueue-version>
```

Every published PartyQueue tag updates `partyqueue-latest`. There is no permanent prerelease channel.

The committed `versionCode` in `smarttubetv/build.gradle` must match the signed APK, `smarttube_partyqueue.json`, and generated release notes. Never override the release `versionCode` only inside GitHub Actions.

The moving release must be created with `--target "$GITHUB_SHA"` so that its Git tag, source commit, update manifest and APK assets refer to the same build.

The former partyqueue-prerelease-latest channel was retired after all maintained installations migrated to versionCode 2476.

## Likely conflict files

- `smarttubetv/build.gradle`
- `common/src/stbeta/res/values/update_urls.xml`
- `common/src/ststable/res/values/update_urls.xml`
- `common/.../PartyQueueSettingsPresenter.java`
- `common/.../partyqueue/*`
- `.github/workflows/partyqueue-build.yml`

Never replace the signing key during a routine upstream update. A different key prevents Android from installing the new APK as an update.

#### Hardware validation

Test device: Xiaomi 4k Gen2 Stick

- GitHub Actions signed release build successful.
- PartyQueue REST API and connection test successful.
- Playback events verified: video_started, video_ended and sponsorblock_skip.
- Automatic queue continuation and prefetch verified.
- Modern UI and PartyQueue settings accessible.
- Android MediaSession title and channel updates verified through ADB.
- Artwork not independently verified.
- SponsorBlock skip precision and long-term stability remain under observation.

#### Final validation (2026-12-14)

- GitHub Actions release build successful.
- In-app update from the previous release successful.
- Update channel `partyqueue-latest` verified.
- Extended playback test on Xiaomi 4K Gen2 Stick successful.
- PartyQueue REST API, queue continuation and playback events verified.
- SponsorBlock skip events verified.
- Modern UI and PartyQueue settings verified.
- MediaSession title and channel updates verified through ADB.
- Artwork and SponsorBlock timing improvements remain under observation.
- PartyQueue v1.1.0 accepted as stable.
