## 2.1.0, 2026-12-29

Added `project-lifecycle`: how a project is created, kept independent, maintained and retired. Based on a survey of ten existing projects.

## 2.0.0, 2026-12-28

Merged 30 skills into 17 by job, cut each to under 6 KB, and made this repository the single source through links. Old skills are in `archive/`.

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2026-05-20]

### Added
- Deployed all 33 skills to `~/.claude/skills/` via manual file copy (CLI lacks `/plugin install`)
- CLAUDE.md updated with context→skill trigger table for Athena project contexts
- Vault Zettels: `20260520-feedback-skill-install-cli-workaround`, `20260520-reference-curated-skills-catalog`

## [2026-05-16]

### Added
- 33 curated engineering skills (process, quality, testing, infra, frontend, AI/agents, docs)
- Plugin config for Stoa (.claude-plugin/plugin.json)
- Comprehensive README with skill catalog and attribution
- Multi-arch Docker support (linux/amd64 + linux/arm64) for Mac Mini + Pi deployment

### Completed
- [i-want-to-build-partitioned-mango] (started: 2026-05-15): Build curated 33-skill repository for Stoa from 6 source repos
