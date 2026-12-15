# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial project structure from BELENTANI/NOIACORE templates
- AGENTS.md, hygiene.yml, .gitleaks.toml, .cursor/rules/hygiene.mdc
- TypeScript/React/Three.js/WebGPU stack configuration
- Python/MCP server structure (if applicable)
- Pre-commit hooks with ruff, pyright, eslint, prettier, gitleaks

### Changed
- N/A

### Deprecated
- N/A

### Removed
- N/A

### Fixed
- N/A

### Security
- N/A

---

## [0.1.0] - {{DATE}}

### Added
- Project initialization
- Core architecture per BELENTANI/NOIACORE standards
- Offline-first asset pipeline (GLB/KTX2/Opus)
- MCP server integration
- WebGL experience framework
- Audio processing pipeline

---

## Versioning Guide

### Semantic Versioning (MAJOR.MINOR.PATCH)

- **MAJOR**: Breaking changes (API, schema, architecture)
- **MINOR**: New features, backwards compatible
- **PATCH**: Bug fixes, backwards compatible

### Commit Types (Conventional Commits)

| Type | Version Bump | Description |
|------|--------------|-------------|
| `feat` | MINOR | Nueva funcionalidad |
| `fix` | PATCH | Corrección de bug |
| `perf` | PATCH | Mejora de rendimiento |
| `refactor` | PATCH | Refactor sin cambio funcional |
| `docs` | - | Solo documentación |
| `style` | - | Formato, sin lógica |
| `test` | - | Tests |
| `chore` | - | Mantenimiento |
| `build` | - | Build system, deps |
| `ci` | - | CI/CD |
| `revert` | - | Revert commit |

### Breaking Changes

Indicar con `!` en el commit o `BREAKING CHANGE:` en el footer:

```bash
feat!: nuevo API de audio incompatible
# o
feat: nuevo API de audio

BREAKING CHANGE: La interfaz AudioProcessor cambió completamente
```

### Release Process

```bash
# 1. Cambios en main
git checkout main && git pull

# 2. Crear changeset
pnpm changeset

# 3. Versionar
pnpm version

# 4. Release
pnpm release
```

---

## Template Variables

- `_TEMPLATES` — Nombre del proyecto
- `{{DATE}}` — Fecha de release (YYYY-MM-DD)
- `{{VERSION}}` — Versión semántica