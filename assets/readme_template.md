<!-- readme template · skill-md-optimizer · see usage notes below -->

> **Usage notes for this template (for the maintainer, not the reader)**
> - Consensus skeleton per §7.0 (five core questions + fixed section order).
> - Replace every `{…}` placeholder with a real value. `{org}` / `{repo}` must come
>   from the actual `git remote` — do not fabricate them.
> - For information you cannot observe (e.g. "why it exists", architecture), keep
>   the placeholder and flag it in your verification report. Do not invent content.
> - Delete whole sections you don't need (e.g. Architecture) instead of leaving
>   empty shells.
> - Multilingual projects: add a language-switch link at the top.
>
> These notes are maintenance guidance for whoever fills in the template; they are
> not instructions to the host agent.

# {ProjectName}

{一句话：动词开头，说清做什么 + 给谁 + 区别点。例「Converts CSV files to Markdown tables.」}

> **Badges:** 3–5 max; each badge carries "changing" info. List only what will
> change. Fill `{org}`/`{repo}` from the real `git remote` — never fabricate.

[![CI Status]({shields-ci-badge-url})]({ci-url})
[![Version]({shields-version-badge-url})]({release-url})
[![License]({shields-license-badge-url})]({license-url})
[![Downloads]({shields-downloads-badge-url})]({package-registry-url})

<!-- Languages section: optional for single-locale projects; keep in sync with
     the main README. -->
## Languages
- [English](./README.md)
- [中文](./README.zh-CN.md)

<!-- TOC rule: only add when body has 5+ H2 sections. Anchor ids are GitHub
     auto-generated (#lowercase). -->
## Table of Contents
- [Getting Started](#getting-started)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Contributing](#contributing)
- [License](#license)

## Getting Started

<!-- Getting-started: shortest path from zero to running (seconds, not a tour).
     Fill the two placeholders below. -->
```bash
# Minimal working example
{quick-start-command}
# Output:
{expected-output}
```

## Installation

<!-- Prerequisites first (runtime / version / OS), then a copy-paste install
     command. -->
### Prerequisites
- {runtime} {version}（例：Python 3.10+）
- {os-requirement}

### Install
```bash
# Package manager (prefer npm/pip/brew)
{install-command}

# Or from source
{git-clone}
cd {repo}
{build-command}
```

## Usage

<!-- Real examples, most-common-first. Each must be self-contained and
     copy-paste-runnable. Libraries: common API; CLIs: common flags;
     APIs: full request + response. -->
### Basic
```{lang}
{most-common-use-case}
```

### Advanced (optional)
```{lang}
{advanced-use-case}
```

## Configuration

<!-- Configuration as a table (columns: Option / Type / Default / Description).
     env rows must match .env.example key-by-key. -->
| Option | Type | Default | Description |
|---|---|---|---|
| `{env_var_name}` | `{type}` | `{default}` | {一句话说明} |

> 完整变量见 [.env.example]({env-example-path})。

## Architecture (optional; delete for single-purpose tools)

<!-- Multi-component projects: use mermaid (GitHub renders natively, no
     broken links). Avoid external image URLs. -->
```mermaid
graph LR
A[Client] --> B[{API Gateway}]
B --> C[{Auth Service}]
B --> D[{Data Service}]
```

## Contributing

<!-- Point to CONTRIBUTING.md; if no CoC, note how to report a bug. -->
Contributions are welcome! Read [CONTRIBUTING.md]({contributing-path}) first.
1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/{change-name}`).
3. Commit your changes (`git commit -m "Add {change-name}"`).
4. Push to the branch (`git push origin feature/{change-name}`).
5. Open a Pull Request.

## License

<!-- Missing license = "all rights reserved" by default, which blocks
     adoption. Fill this in. -->
Distributed under the {LICENSE} License. See [{LICENSE_FILE}]({license-file-path}) for more information.

<!-- Optional: acknowledgments / status. -->
## Status
{production-ready | beta | experimental}

## Acknowledgments (optional)
{credits}

<!--
Maintenance conventions (from §7.2):
- Any PR that changes install/config/API must update this README in the same
  PR (no follow-up commits).
- Pin `Last updated: {YYYY-MM-DD}` at the top of volatile docs.
- Keep OUT of the README: architecture detail (docs/architecture.md), full API
  (generated docs), changelog (Releases), origin story (blog), 20 badges.
-->
