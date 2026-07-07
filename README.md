# iOS TestFlight Lifecycle

A skill for taking iOS/macOS apps from idea to TestFlight, whether the agent is
working from a Linux VPS with no Mac or from a local Mac with Xcode.

## What It Covers

- Scaffold a new app using the team's Cloudflare Worker + D1 backend pattern.
- Copy and adapt native SwiftUI/XcodeGen app templates.
- Add GitHub Actions compile and TestFlight release workflows.
- Release existing apps by bumping `MARKETING_VERSION`, dispatching uploads,
  and verifying GitHub Actions logs.
- Run a local Mac build/archive/upload path when Xcode is available.
- Debug signing, bundle id, workflow, upload, and stale-ref failures.

## Compatibility

| Environment | Supported | Path |
| --- | --- | --- |
| Linux VPS | Yes | Edit/scaffold on VPS, build/sign/upload through GitHub-hosted macOS runners. |
| Local Mac | Yes | Use XcodeGen, `xcodebuild`, and App Store Connect upload tooling locally. |
| Hybrid VPS + Mac | Yes | Use Git as the handoff; keep backend/CI work on VPS and Xcode validation/upload on Mac. |

The VPS/GitHub path remains the default reproducible release route. The Mac path
is available when the user explicitly wants local Xcode validation, local
archive/export, or local upload.

## Install

The skill lives in this folder:

```text
ios-testflight-lifecycle/
```

Use this GitHub folder link when an installer asks for the folder containing
`SKILL.md`:

```text
https://github.com/Cole-Will-I-Am/-ios-testflight-lifecycle/tree/main/ios-testflight-lifecycle
```

For a local Claude install:

```bash
git clone https://github.com/Cole-Will-I-Am/-ios-testflight-lifecycle.git /tmp/ios-testflight-lifecycle
mkdir -p ~/.claude/skills
cp -R /tmp/ios-testflight-lifecycle/ios-testflight-lifecycle ~/.claude/skills/ios-testflight-lifecycle
```

For a local Codex install:

```bash
git clone https://github.com/Cole-Will-I-Am/-ios-testflight-lifecycle.git /tmp/ios-testflight-lifecycle
mkdir -p ~/.codex/skills
cp -R /tmp/ios-testflight-lifecycle/ios-testflight-lifecycle ~/.codex/skills/ios-testflight-lifecycle
```

## Use

Example prompts:

```text
Use $ios-testflight-lifecycle to scaffold a new SwiftUI app and prepare its first TestFlight build.
```

```text
Use $ios-testflight-lifecycle to bump this app and upload the latest build to TestFlight from GitHub Actions.
```

```text
Use $ios-testflight-lifecycle to archive and upload this app from my local Mac.
```

## Security

Do not commit Apple, Cloudflare, GitHub, or App Store Connect credentials. The
skill documents secret names and auth flows, but secrets belong in local
environment files, GitHub repository secrets, Xcode account state, or platform
secret stores.
