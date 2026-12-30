# Windows RDP on GitHub Actions

A workflow that starts a temporary Windows machine on a GitHub-hosted runner and makes it reachable over Tailscale, for hands-on development and testing on Windows.

## Disclaimer

- **Intended use:** software development, testing and debugging on Windows.
- **Not intended for:** use as a personal PC, a VPS or an always-on server, or for mining, hosting, or any other activity that GitHub does not allow.
- You are responsible for how you use this workflow. Follow the [GitHub Terms for Additional Products and Features](https://docs.github.com/en/site-policy/github-terms/github-terms-for-additional-products-and-features#actions) and the [GitHub Acceptable Use Policies](https://docs.github.com/en/site-policy/acceptable-use-policies/github-acceptable-use-policies). GitHub may restrict Actions or the account if they are broken.
- Provided "as is", without warranty of any kind. The machine is temporary, and data on it can be lost at any time.
- This project is not affiliated with or endorsed by GitHub, Microsoft or Tailscale.

## Workflows

| File | What it does |
|---|---|
| `windows-rdp.yml` | Starts the machine, connects it to Tailscale, and saves an encrypted copy of the user profile at the end |
| `keep-profile.yml` | Reads the saved profile every 3 days so that it is not removed from the cache |

## Security

- Passwords and keys are stored only in GitHub Actions secrets, never in this repository.
- The machine is reachable only from the owner's Tailscale network.
- The saved profile is encrypted with AES-256 before it is stored.
