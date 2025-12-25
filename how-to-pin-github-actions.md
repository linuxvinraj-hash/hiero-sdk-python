# How to Pin GitHub Actions to the Correct Commit Hash

## Why Pin GitHub Actions?

GitHub Actions can be referenced in three ways:

```yaml
uses: owner/action@v1      # floating tag
uses: owner/action@v4      # major version tag
uses: owner/action@<sha>   # pinned commit hash (recommended)
```

Pinning to a commit hash is the most secure and reliable option because:

- Tags (`v1`, `v4`, `latest`) can move
- A compromised release cannot silently change behaviour
- Security tools (e.g. StepSecurity) require pinned SHAs

This guide explains how to find the correct commit hash for the latest release of an action and how to handle outdated or deprecated SHAs.

---

## Step-by-Step: How to Find the Correct Commit Hash

### Step 1: Open the Action’s GitHub Repository

Examples:
- `step-security/harden-runner`
- `actions/checkout`
- `tcort/github-action-markdown-link-check`

Tip: Prefer official repos linked from the GitHub Marketplace and check that they have positive ratings and active maintenance.

---

### Step 2: Go to the Releases Page

Click the **Releases** tab  
Choose the latest stable release (not a pre-release unless required)

---

### Step 3: Copy the Commit SHA

On the release page you will see a commit reference like:

```
commit 8ad08a8b9c0...
```

Copy the **full SHA** (40 characters).

---

### Step 4: Use the SHA in Your Workflow

Example:

```yaml
- name: Checkout repository
  uses: actions/checkout@8ad08a8b9c048b4beea98be0c695932e3d449998
  # v4.1.0
```

Always add a comment with the version tag.
This helps future maintainers understand what SHA is being used.

---

## Additional Tips

- Re-check SHAs when upgrading versions
- Avoid floating tags in security-sensitive workflows
- If security tools warn about a SHA, upgrade to a newer release
- Document your changes in PRs

---

## Summary

| Reference Type      | Moves? | Secure? | Recommended? |
|--------------------|--------|---------|--------------|
| `latest`           | Yes    | ❌ No   | ❌           |
| `v1`, `v4`         | Sometimes | ⚠️ Medium | ⚠️ |
| `<commit-sha>`     | No     | ✅ Yes | ✅ ✔️ |

Pinning ensures:
✔ predictable builds  
✔ protection from supply-chain attacks  
✔ compliance with security best practices
