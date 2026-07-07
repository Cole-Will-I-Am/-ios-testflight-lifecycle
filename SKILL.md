---
name: ios-testflight-lifecycle
description: >
  Scaffold, build, and ship iOS/macOS apps to TestFlight from this Linux VPS
  with no Mac, using the team's Cloudflare Worker + D1 backend pattern, native
  SwiftUI/XcodeGen app templates, and GitHub-hosted macOS release workflows.
  Use when asked to create a new iOS app, wire its backend/client/CI, cut or
  verify a TestFlight build, bump an app version, debug iOS CI/signing/upload
  failures, or get an existing app's latest build onto TestFlight.
---

# iOS TestFlight Lifecycle

Use this skill for the whole path from a new app idea to a verified
TestFlight upload, or for only the release/debug phase of an existing app.

## Choose The Mode

- **New app**: run Scaffold Mode first, then Release Mode after the compile
  workflow passes.
- **Existing app**: run Release Mode only.
- **Upload/debug request**: start at Release Mode, then use Debugging Checks
  for failures or suspicious successes.

Never commit Apple, Cloudflare, or GitHub secrets. Use repository secret names
and local environment files, but do not print, paste, or publish credential
values.

## Local Conventions

- There is no Mac in the loop. Build, sign, archive, and upload through
  GitHub-hosted macOS runners.
- Copy known-good templates instead of hand-writing workflows from memory.
- Pure Swift apps should copy from the simplest matching sibling app.
- Rust-core apps should copy from the Rust-core sibling and build the iOS
  xcframework before Xcode archives.
- Existing local references include:
  - `/root/negotiator` for the full backend + app + CI shape.
  - `/root/negotiator/server` for Cloudflare Worker + D1 backend scaffolding.
  - `/root/AI_Debate_App` for a simple pure-Swift iOS app pattern.
  - `/root/Ollama-Cloud-App` and `/root/vps-ollama-app` for iOS/macOS Swift
    variants.
  - `/root/Logos` for Rust-core iOS packaging with an xcframework.

## Scaffold Mode

Use this mode when creating a brand-new app.

1. Create or clone the target repo.
2. If the app needs a backend, copy the Cloudflare Worker + D1 server pattern:
   - Keep the auth/session spine and request helpers from the template.
   - Replace only the domain tables, route handlers, and app-specific logic.
   - Create and migrate the D1 database.
   - Bind Worker routes under the app's intended hostname.
   - Put API keys into Worker secrets; do not write them into source files.
   - Deploy the Worker and prove the live API with a curl or Node smoke test
     before building the iOS client.
3. Copy the SwiftUI app shape from the closest sibling:
   - Use the existing `Sources/{App,Views,Theme}` layout.
   - Reuse stable device identity and generic authenticated backend client
     patterns where applicable.
   - Drive navigation through a small store/router rather than scattering
     app state through views.
4. Configure XcodeGen:
   - Set the app name, scheme, bundle identifier, deployment target, sources,
     asset catalog, and `MARKETING_VERSION`.
   - Use the existing Apple team and signing style from the sibling workflow
     or repository secrets.
   - Add an app icon asset and accent color.
   - Use a storyboard launch screen only when a custom launch image is needed.
5. Copy CI from a sibling:
   - `.github/workflows/ios.yml` for compile/test.
   - `.github/workflows/ios-release.yml` for manual TestFlight upload.
   - Any certificate cleanup script used by the sibling if the app hits the
     development-certificate cap.
6. Complete one-time gates:
   - Ensure the repo can run GitHub-hosted macOS Actions.
   - Register the bundle identifier in App Store Connect.
   - Create the App Store Connect app record in the browser when required.
   - Set repository secrets for App Store Connect API auth using the existing
     secret names used by sibling apps.
7. Push `main`, wait for `ios.yml`, and fix compile errors before spending a
   release build.

After the compile workflow succeeds, continue with Release Mode.

## Release Mode

Use this mode for existing apps and for the final step of Scaffold Mode.

1. Start from a clean, current `main`.
   - Pull/rebase normally.
   - Do not force-push `main`.
   - If work is on a feature branch, verify it can fast-forward cleanly.
2. Run the local gate appropriate to the app:
   - Rust-core apps: run formatting, clippy, and workspace tests before
     pushing.
   - Pure-Swift apps: rely on the GitHub compile/test workflow, but inspect
     obvious XcodeGen or project file edits locally.
3. Bump `MARKETING_VERSION` in the app's `project.yml` for every TestFlight
   build. The build number should come from the GitHub run number.
4. Commit and push `main`.
5. Wait for GitHub's `main` ref to settle before dispatching the release:

   ```bash
   HEAD_SHA=$(git rev-parse HEAD)
   REPO=$(gh repo view --json nameWithOwner -q .nameWithOwner)
   until [ "$(gh api "repos/$REPO/commits/main" -q .sha)" = "$HEAD_SHA" ]; do
     sleep 5
   done
   ```

6. Dispatch the release workflow:

   ```bash
   gh workflow run ios-release.yml --ref main -f upload=true
   ```

7. Capture and verify the run:

   ```bash
   RUN=$(gh run list --workflow=ios-release.yml --limit 1 --json databaseId -q '.[0].databaseId')
   while [ "$(gh run view "$RUN" --json status -q .status)" != completed ]; do
     sleep 20
   done
   gh run view "$RUN" --json status,conclusion,headSha \
     -q '"status="+.status+" conclusion="+(.conclusion//"none")+" headSha="+.headSha'
   gh run view "$RUN" --log | grep -iE "UPLOAD SUCCEEDED|Delivery UUID|UPLOAD FAILED|ERROR ITMS|Validation failed"
   ```

Success requires both `conclusion=success` and an upload marker such as
`UPLOAD SUCCEEDED` plus a delivery UUID. Also confirm the run `headSha` matches
the commit intended for release.

## Debugging Checks

- **No workflow logs**: check whether the repo is private and blocked by
  Actions billing or macOS minutes.
- **Bundle id missing**: register it in App Store Connect before the archive
  can sign.
- **Cloud signing or profile failure**: verify the App Store Connect API key
  has the required role, the app record exists, and the workflow uses the
  correct team and bundle identifier.
- **`altool` exits 0 but upload failed**: trust log markers, not process exit
  alone. Grep for failure strings.
- **Release built the old commit**: compare workflow `headSha` with local
  `HEAD`; redispatch after `main` settles if they differ.
- **Development certificate cap**: add or run the sibling certificate cleanup
  script before archive.
- **App opens but cannot reach backend on device**: iOS needs a public HTTPS
  backend; localhost or cleartext endpoints will not work on TestFlight
  devices.
- **Model JSON responses are blank or schema-shifted**: retry without strict
  JSON mode, increase token budget, parse the first JSON object leniently, and
  read common field aliases in the client.
- **Markdown appears as literal asterisks**: render model text through
  `AttributedString(markdown:)` with a plain-text fallback.

## Report Back

For scaffold work, report the repo, backend URL, compile workflow status, and
remaining App Store Connect browser steps.

For release work, report the commit SHA, marketing version, workflow run id,
workflow conclusion, upload marker, delivery UUID when present, and whether the
workflow `headSha` matched the intended commit. Note that Apple processing can
take several minutes after a successful upload.
