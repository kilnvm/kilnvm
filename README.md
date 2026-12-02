# KilnVM

> Let people try your CLI right in the browser. Real `linux/amd64` container sandboxes for guided interactive labs and live docs terminals.

[KilnVM](https://kilnvm.dev/) boots isolated microVMs from your Dockerfile or container image so developers can run real Go, Rust, Python, SQLite, and DuckDB CLIs directly inside your documentation or standalone `/lab/<slug>` walkthroughs with zero local setup.

## Quick Links

- **Website & Free Sandbox:** https://kilnvm.dev
- **System Status (90-Day Uptime & Latency):** https://kilnvm.dev/status
- **Live Open-Source CLI Demos:** https://kilnvm.dev/examples
- **Framework Guides (Mintlify, Docusaurus, VitePress, MkDocs, Nextra, Fumadocs, Starlight, ReadMe):** https://kilnvm.dev/integrations
- **Documentation & `kiln.yaml` Reference:** https://kilnvm.dev/docs
- **GitHub Action (`kilnvm/sync-action` v1):** https://github.com/kilnvm/sync-action
- **Embed SDKs (`kilnvm/sdks` v1.0.0):** https://github.com/kilnvm/sdks ([`kilnvm-embed`](https://www.npmjs.com/package/kilnvm-embed), [`kilnvm-react`](https://www.npmjs.com/package/kilnvm-react), [`docusaurus-plugin-kilnvm`](https://www.npmjs.com/package/docusaurus-plugin-kilnvm))
- **Starter Templates:** [`kilnvm/docusaurus-starter`](https://github.com/kilnvm/docusaurus-starter) · [`kilnvm/nextra-starter`](https://github.com/kilnvm/nextra-starter)

## 2-Line Docs Embed

```html
<div data-kilnvm-project="proj_your_project_id" data-kilnvm-cmd="mycli --help"></div>
<script src="https://kilnvm.dev/kilnvm-embed.js" defer></script>
```

## Sync `kiln.yaml` Labs & Images in CI

```yaml
- uses: kilnvm/sync-action@v1
  with:
    api-key: ${{ secrets.KILNVM_API_KEY }}
    project-id: proj_your_project_id
    kiln-yaml: kiln.yaml
    public-image: ghcr.io/your-org/your-cli:${{ github.ref_name }}
```
