# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-03-27

### Added
- **Dual-mode teaching system**
  - Concise mode: 3-step quick Q&A
  - Detailed mode: 7-step comprehensive teaching
- **Three-tier user adaptation**
  - Advanced users: MCP global memory
  - Intermediate users: File-based memory
  - Basic users: Context-only (silent fallback)
- **Structured thinking integration**
  - Auto-detect sequential-thinking MCP
  - Embedded reasoning template as fallback
- **Exam-oriented design**
  - Exam importance markers (⭐⭐⭐ / ⭐⭐ / ⭐)
  - Question templates
  - Answer standards
- **Memory system**
  - Knowledge tracking
  - Error recording
  - Mode preferences
- **Multi-platform support**
  - Claude Code / OpenCode
  - Cursor (.cursor/rules/)
  - Windsurf (.windsurfrules)
  - GitHub Copilot (.github/copilot-instructions.md)
- **Documentation**
  - Complete README with badges
  - CONTRIBUTING guide
  - GitHub Issue templates

### Features
- Mode switching commands ("详细模式", "简明模式", "举个例子")
- Prerequisite review with memory detection
- Integration with guided-learning skill boundary
- Silent degradation for basic users

---

## Future Plans

- [ ] Multi-language support (English teaching mode)
- [ ] Integration with more AI platforms
- [ ] Community skill templates
- [ ] Performance analytics

---

[1.0.0]: https://github.com/GlacierXiaowei/structured-learning-skill/releases/tag/v1.0.0