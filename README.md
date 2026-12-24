# MOS Docker Templates

**Install these containers on [MOS](https://mos-official.net) with prefilled settings.** The
templates are in the JSON format of the MOS Docker app store.

## Templates

| Template | Image | Description |
|---|---|---|
| [bitcoind](docker/bitcoind.json) | `ghcr.io/anym001/docker-bitcoind` | Bitcoin Core full node |
| [electrs](docker/electrs.json) | `ghcr.io/anym001/docker-electrs` | Electrum server (Rust), companion to bitcoind |
| [healthlog](docker/healthlog.json) | `ghcr.io/anym001/healthlog` | Self-hosted Apple Health analysis |
| [pocketlog](docker/pocketlog.json) | `ghcr.io/anym001/pocketlog` | Self-hosted household budget book (PWA) |
| [pocketlog-importer](docker/pocketlog-importer.json) | `ghcr.io/anym001/pocketlog-importer` | Bank CSV importer for PocketLog |
| [portfolio-performance](docker/portfolio-performance.json) | `ghcr.io/ich777/portfolio-performance` | Portfolio tracking tool (third-party image) |
| [teddycloud](docker/teddycloud.json) | `ghcr.io/toniebox-reverse-engineering/teddycloud` | Self-hosted Toniebox cloud replacement (third-party image) |

## Contributing

Bug reports and pull requests are welcome. For problems with an application itself, please use
the repository of that application.

## License

The templates are provided without warranty. The applications they install have their own
licenses.

---

Built with [Claude Code](https://claude.com/claude-code)
