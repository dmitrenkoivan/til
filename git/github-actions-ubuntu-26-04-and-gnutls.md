# GitHub Actions on Ubuntu 26.04 & Kubuntu GnuTLS Push Fixes

- **GitHub Actions `ubuntu-latest` (Ubuntu 26.04):** Pre-built Python `3.9` is no longer available in `actions/setup-python`; use `["3.10", "3.12", "3.13"]` in CI matrices and upgrade `actions/checkout@v7` + `actions/setup-python@v7` for Node.js 24.
- **Fixing `gnutls_handshake()` on Ubuntu/Kubuntu `git push`:**
  - Force HTTP/1.1: `git config --global http.version HTTP/1.1`, or
  - Switch the remote to SSH (`git@github.com:<user>/<repo>.git`) using `gh ssh-key add ~/.ssh/id_ed25519.pub`.
