# Pyro Plugin Index

Catalog for packages distributed through Pyro's Package Manager. Plugin source and release archives live in their respective repositories, not here.

To propose a package or update, open a pull request with the source repository, version tag, HTTPS release archive URL, SHA-256 digest, supported Pyro versions, and requested permissions. Do not replace an archive in place; publish a new version.

Maintainers review the publisher, archive, digest, manifest, permissions, and compatibility before accepting an entry. Only approved catalog revisions should be signed and served. Signing keys must stay out of this repository and must not be accessible to external PR jobs.


## Install Tetris From This Index

This catalog publishes a detached Ed25519 signature. The pinned public key below is required; unsigned or invalid revisions are rejected.

Add to `pyro_settings.moon` (next to the `pyro` executable; merge the key into your existing settings table if you have one):

```moonscript
{
  plugin_indexes: {
    {
      name: "movablecode"
      url: "https://raw.githubusercontent.com/movablecode/pyro-plugin-index/main/index.json"
      pubkey: "41414666c6b1bc30c8a509f9a2f73175d3f1ed6e6a2187fa8f26769759bb04a2"
      allow_unsigned: false
    }
  }
}
```

Then in `pyro`:

1. `Package: Install Plugin` and select `tetris` (channel `movablecode`).
2. `Package: Reload Plugins` (or restart `pyro`) to register it.
3. Run `Tetris: Play`.

Requirement: a Pyro build that carries the main-VM TUI timer. The current timer candidate lives on branch `dev/tui-timer`, not `main`; the current main build is below the required 0.5.106.
