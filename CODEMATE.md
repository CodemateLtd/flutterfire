# Codemate FlutterFire Fork

This document describes how Codemate maintains a patched fork of [firebase/flutterfire](https://github.com/firebase/flutterfire), how to consume it, and how to keep it up to date.

## Repository

**Fork:** https://github.com/CodemateLtd/flutterfire

**Remotes (local setup):**
| Remote | URL |
|--------|-----|
| `origin` | https://github.com/CodemateLtd/flutterfire.git |
| `upstream` | https://github.com/firebase/flutterfire.git |

---

## Branch & Tag Structure

| Name | Type | Base | Purpose |
|------|------|------|---------|
| `codemate` | branch | upstream `main` | Accumulates all Codemate-specific patches on top of upstream main |
| `cm/firebase_ai-vX.Y.Z` | branch | upstream release tag | Release branch for a specific upstream version + cherry-picked patches |
| `firebase_ai-vX.Y.Z-cm.N` | tag | tip of release branch | Pinned release tag — this is what consumers point their git dependency at |

### Current releases

| Tag | Based on | Patches included |
|-----|----------|-----------------|
| `firebase_ai-v3.12.1-cm.1` | `firebase_ai-v3.12.1` | Allow custom `ApiClient` for `generativeModel` ([#17960](https://github.com/firebase/flutterfire/issues/17960)) |

---

## Consuming as a Git Dependency

In your Flutter app's `pubspec.yaml`, replace the pub.dev dependency with a git reference pointing at the release tag:

```yaml
dependencies:
  firebase_ai:
    git:
      url: https://github.com/CodemateLtd/flutterfire.git
      ref: firebase_ai-v3.12.1-cm.1
      path: packages/firebase_ai/firebase_ai
```

Run `flutter pub get` after changing the ref.

**Always pin to a tag, not a branch.** Tags are immutable; branches move.

---

## What Patches Are Included

### Allow custom `ApiClient` for `generativeModel`

Adds an optional `client` parameter to `FirebaseAI.createGenerativeModel`, making it possible to inject a custom `ApiClient` for use cases like middleware, custom proxies, and timeout configuration.

**Files changed:**
- `packages/firebase_ai/firebase_ai/lib/firebase_ai.dart` — exports `ApiClient`
- `packages/firebase_ai/firebase_ai/lib/src/firebase_ai.dart` — adds `ApiClient? client` parameter

**Usage:**
```dart
final model = FirebaseAI.googleAI().generativeModel(
  model: 'gemini-2.0-flash',
  client: MyCustomApiClient(),
);
```

`ApiClient` is defined in `package:firebase_ai/src/client.dart` (already present in the upstream package but not previously exposed publicly).

---

## Workflows

### Adding a new Codemate patch

1. Make sure your local `codemate` branch is up to date:
   ```sh
   git fetch upstream
   git checkout codemate
   git rebase upstream/main
   ```

2. Implement the change and commit it to `codemate`:
   ```sh
   git add ...
   git commit -m "feat(firebase_ai): describe the change"
   git push origin codemate
   ```

3. If you need this patch in an existing release (e.g. to cut `cm.2`), cherry-pick it onto the release branch — see "Cutting a new Codemate release" below.

---

### Picking up a new upstream release

When upstream publishes a new `firebase_ai-vX.Y.Z` release:

1. Fetch the new tag:
   ```sh
   git fetch upstream firebase_ai-vX.Y.Z
   ```

2. Create a release branch from the tag:
   ```sh
   git checkout -b cm/firebase_ai-vX.Y.Z firebase_ai-vX.Y.Z
   ```

3. Cherry-pick all commits from the `codemate` branch that are not in upstream. Find them with:
   ```sh
   git log --oneline codemate ^upstream/main
   ```
   Then pick them in order (oldest first):
   ```sh
   git cherry-pick <sha1> <sha2> ...
   ```
   Resolve any conflicts, then `git cherry-pick --continue`.

4. Bump the version in `packages/firebase_ai/firebase_ai/pubspec.yaml`:
   ```sh
   # Change: version: X.Y.Z
   # To:     version: X.Y.Z-cm.1
   ```

5. Commit, tag, and push:
   ```sh
   git add packages/firebase_ai/firebase_ai/pubspec.yaml
   git commit -m "chore(firebase_ai): bump version to X.Y.Z-cm.1"
   git tag firebase_ai-vX.Y.Z-cm.1
   git push origin cm/firebase_ai-vX.Y.Z
   git push origin firebase_ai-vX.Y.Z-cm.1
   ```

6. Update consumers to point at the new tag.

---

### Cutting a new Codemate release on an existing upstream version

Use this when adding a new patch to an already-released upstream version (e.g. going from `cm.1` to `cm.2`):

1. Checkout the existing release branch:
   ```sh
   git checkout cm/firebase_ai-vX.Y.Z
   ```

2. Cherry-pick the new commit(s) from `codemate`:
   ```sh
   git cherry-pick <sha>
   ```

3. Bump the version:
   ```sh
   # Change: version: X.Y.Z-cm.1
   # To:     version: X.Y.Z-cm.2
   git add packages/firebase_ai/firebase_ai/pubspec.yaml
   git commit -m "chore(firebase_ai): bump version to X.Y.Z-cm.2"
   ```

4. Tag and push:
   ```sh
   git tag firebase_ai-vX.Y.Z-cm.2
   git push origin cm/firebase_ai-vX.Y.Z
   git push origin firebase_ai-vX.Y.Z-cm.2
   ```

---

### Rebasing `codemate` after upstream advances

The `codemate` branch should track upstream `main` closely to keep cherry-picks conflict-free:

```sh
git fetch upstream
git checkout codemate
git rebase upstream/main
git push origin codemate --force-with-lease
```

Do this periodically and especially before creating a new release branch.

---

## Version Naming Convention

```
firebase_ai-vX.Y.Z-cm.N
                └── upstream version
                         └── Codemate patch iteration (1, 2, 3…)
```

`X.Y.Z-cm.N` is valid Dart pre-release semver. Pub treats it as older than `X.Y.Z`, so it will not be accidentally resolved over the stable upstream version in mixed dependency graphs.
