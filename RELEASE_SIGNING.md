# Release signing

Android only installs an update whose signing certificate is **identical** to the
installed app's. If CI signs with a fresh key, every existing user has to uninstall
first — which is what used to happen, because the workflow passed no signing
material and `scripts/build_apk.sh` generated a throwaway keystore per build.

## What to configure

A permanent keypair was generated for this project and is **not** committed
(`signing/*.jks` is git-ignored). Store it in the repository's Actions secrets:

| Secret | Value |
| --- | --- |
| `ANDROID_KEYSTORE_BASE64` | base64 of `signing/omit-release.jks` (single line) |
| `ANDROID_KEYSTORE_PASSWORD` | *(the keystore password - not recorded in this repo)* |
| `ANDROID_KEY_PASSWORD` | *(the key password - not recorded in this repo)* |
| `ANDROID_KEY_ALIAS` | `omit` |
| `RELEASE_CERT_SHA256` | `26:1D:03:72:01:14:64:8D:74:4A:13:92:FD:07:7D:74:F0:93:C6:16:5D:14:5B:00:55:EA:49:01:B0:EE:9F:9F` |

Certificate subject is `CN=Omit Shield, OU=Mobile, O=Omit, L=Jaipur, ST=RJ, C=IN`,
valid until 2054.

> The fingerprint **must keep its colons**. The publish job extracts it with
> `openssl x509 -fingerprint -sha256`, which prints colon-separated hex, and
> compares the two strings exactly. A colon-free value fails the build with
> `::error title=Signing identity changed::`.

## Checking the five values locally

```bash
# The base64 blob (must be one line, no wrapping)
base64 -w0 signing/omit-release.jks

# Passwords and alias used by the key as shipped
keytool -list -v -keystore signing/omit-release.jks -alias omit   # prompts for the password

# The exact fingerprint string to paste into RELEASE_CERT_SHA256
keytool -list -v -keystore signing/omit-release.jks \
  -alias omit | grep 'SHA256:' | sed 's/.*SHA256: //'
```

Without these secrets the build still succeeds (useful for pull requests) but logs
a warning, and the publish job prints `::warning title=No pinned certificate::`.
With `RELEASE_CERT_SHA256` set, the publish job **fails** if the APK certificate
differs, so a broken identity can never reach `downloads/Omit.apk`.

## Local builds

```bash
# throwaway key, not installable over a previous release
ALLOW_EPHEMERAL_KEY=1 ./scripts/build_apk.sh dist-release/Omit.apk

# real release key
SIGNING_KEYSTORE=signing/omit-release.jks \
SIGNING_STORE_PASS=... SIGNING_KEY_PASS=... SIGNING_KEY_ALIAS=omit \
./scripts/build_apk.sh dist-release/Omit.apk
```

The build log prints the keystore SHA-256 so any release can be traced back to a
specific identity.

## Already-broken installs

Every Omit APK published before this change was signed with a different throwaway
key, so those installs cannot be updated in place. One uninstall (which clears the
app's data) is required **once**; every release after that updates cleanly.
