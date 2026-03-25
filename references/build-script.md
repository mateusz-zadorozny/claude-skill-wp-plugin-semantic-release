# build-release.sh Template

This script is called by semantic-release via `@semantic-release/exec` during the `prepare` step, and also reused by the `beta-release.yml` workflow for manual beta builds. It:
1. Updates the `Version:` line in the main plugin file
2. Creates a clean ZIP file excluding development files and markdown files
3. For beta versions (version string contains "beta"), uses a `-beta` directory suffix so WordPress treats it as a separate plugin

## Template

```bash
#!/bin/bash
set -e

VERSION="$1"
if [ -z "$VERSION" ]; then
  echo "Usage: bash build-release.sh <version>"
  exit 1
fi

echo "Building release v${VERSION}..."

# Update plugin file version
sed -i -E "s/^( *\* *Version: *).*/\1${VERSION}/" {{PLUGIN_FILE}}

# Beta releases use a separate directory name so WordPress treats them
# as a distinct plugin — enables side-by-side testing of stable and beta
if [[ "$VERSION" == *"beta"* ]]; then
  DIR_NAME="{{PLUGIN_SLUG}}-beta"
else
  DIR_NAME="{{PLUGIN_SLUG}}"
fi

# Create clean ZIP with consistent directory name
TMPDIR=$(mktemp -d)
PLUGIN_DIR="${TMPDIR}/${DIR_NAME}"
mkdir -p "${PLUGIN_DIR}"

rsync -a \
  --exclude='.git' \
  --exclude='.github' \
  --exclude='.claude' \
  --exclude='node_modules' \
  --exclude='.releaserc.json' \
  --exclude='.gitignore' \
  --exclude='package.json' \
  --exclude='package-lock.json' \
  --exclude='build-release.sh' \
  --exclude='beta.sh' \
  --exclude='*.md' \
  --exclude='.env' \
  --exclude='.env.example' \
  --exclude='tests' \
  --exclude='test-results' \
  --exclude='playwright-report' \
  --exclude='playwright.config.*' \
  . "${PLUGIN_DIR}/"

cd "${TMPDIR}"
zip -qr "${OLDPWD}/{{PLUGIN_SLUG}}.zip" "${DIR_NAME}/"
cd "${OLDPWD}"
rm -rf "${TMPDIR}"

echo "Created {{PLUGIN_SLUG}}.zip (v${VERSION}, dir: ${DIR_NAME})"
```

## Notes

- **`*.md` files excluded by default** — markdown files (README.md, CONTRIBUTING.md, CHANGELOG.md, etc.) are stripped from release packages. They add weight but serve no purpose in a running WordPress installation.
- The `rsync --exclude` list covers common development files. Add project-specific exclusions as needed (e.g., `composer.json`, `docs/`, benchmark files).
- The `sed -i -E` command uses GNU extended regex syntax — correct for GitHub Actions (Ubuntu). It does NOT work on macOS — but it only runs in CI, never locally.
- The beta directory logic is always included. For stable releases the condition never matches. For beta releases (via `beta-release.yml` workflow), the version contains "beta" and the `-beta` directory suffix is used.
- The ZIP file name is always `{{PLUGIN_SLUG}}.zip` — this must match the `assets.path` in `.releaserc.json`.
- Make this file executable after creating it: `chmod +x build-release.sh`
