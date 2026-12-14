# Autotouch Homebrew Tap

[![CI](https://github.com/Autotouch-AI/homebrew-tap/actions/workflows/ci.yml/badge.svg)](https://github.com/Autotouch-AI/homebrew-tap/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Official Homebrew tap for [Autotouch AI](https://www.autotouch.ai).

Autotouch is the AI-first sales engagement platform for growing sales teams. AI agents research accounts, find verified emails and mobiles, build sequences and queue parallel-dialer calls. Reps approve every email and message before it goes out, and have the conversations.

## Install

```bash
brew tap Autotouch-AI/tap
brew install autotouch
```

Or install directly in one command:

```bash
brew install Autotouch-AI/tap/autotouch
```

## Verify Installation

```bash
autotouch --help
```

This formula installs both the `autotouch` and `smart-table` CLI commands from [`autotouch-cli`](https://pypi.org/project/autotouch-cli/) in an isolated Python virtual environment.

## Authentication

Generate a scoped Developer API Key in [Autotouch](https://app.autotouch.ai) (**Settings -> Developer API Keys**), then configure your environment:

```bash
export SMARTTABLE_TOKEN="your-api-key"
autotouch auth check
```

See the [CLI Documentation](https://www.autotouch.ai/docs/api/cli) and [Autotouch Docs](https://www.autotouch.ai/docs) for full command references and authentication options.

## Upgrade

```bash
brew update
brew upgrade autotouch
```

## Uninstall

```bash
brew uninstall autotouch
brew untap Autotouch-AI/tap
```

## Related Links

- [Autotouch AI](https://www.autotouch.ai)
- [Documentation](https://www.autotouch.ai/docs)
- [CLI Documentation](https://www.autotouch.ai/docs/api/cli)
- [PyPI Package (`autotouch-cli`)](https://pypi.org/project/autotouch-cli/)

## License

MIT — see [LICENSE](LICENSE).
