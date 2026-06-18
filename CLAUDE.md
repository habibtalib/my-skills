# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repository contains a collection of custom Claude Code skills designed to enhance development productivity. Skills are organized in the `skills/` directory and can be distributed via NPM packages or installed manually.

## Project Structure

```
my-skills/
├── skills/                           # All skill implementations
│   ├── card-news-generator/         # Instagram-style card generator (solid backgrounds)
│   ├── card-news-generator-v2/      # Card generator with background image support
│   ├── code-changelog/              # Auto-document code changes with HTML viewer
│   ├── codex/                       # OpenAI Codex CLI integration
│   ├── codex-claude-loop/           # Dual-AI engineering loop (Claude + Codex)
│   ├── codex-claude-cursor-loop/    # Triple-AI loop (Claude + Codex + Cursor)
│   ├── flutter-init/                # Flutter Clean Architecture project generator
│   ├── landing-page-guide/          # Landing page creation guide (11 essential elements)
│   ├── meta-prompt-generator/       # Custom slash command generator
│   ├── midjourney-cardnews-bg/      # Midjourney prompt generator for card backgrounds
│   ├── nextjs15-init/               # Next.js 15 App Router project generator
│   ├── prompt-enhancer/             # Context-aware prompt enhancement
│   └── web-to-markdown/             # Web page to markdown converter (3 modes)
├── .claude/skills/                  # Local project skills (installed via NPM)
├── backup/                          # Backup of previous skill versions
├── test-project/                    # Test project directory
├── README.md                        # Main documentation
├── SKILL_DISTRIBUTION_GUIDE.md      # NPM package distribution guide
└── package.json                     # Not present yet (needed for NPM distribution)
```

## Skill Architecture

### Skill File Structure
Each skill follows this pattern:
```
skills/[skill-name]/
├── SKILL.md              # Main skill definition (required)
├── README.md             # User documentation
├── references/           # Detailed guides (optional)
└── [implementation files] # Python, JS, or other files
```

### Skill Metadata Format
Skills use YAML frontmatter in `SKILL.md`:
```yaml
---
name: skill-name
description: Brief description for slash command
---
```

## Distribution Methods

### NPM Package Distribution
Skills can be distributed as scoped NPM packages following this pattern:
```bash
npx claude-plugins skills install @your-org/claude-skills/skill-name
```

See `SKILL_DISTRIBUTION_GUIDE.md` for:
- NPM package structure setup
- Publishing and versioning workflow
- Semantic versioning guidelines
- Update deployment process

### Manual Installation
```bash
# Global (user skills)
cp -r skills/* ~/.claude/skills/

# Project-specific
cp -r skills/* ./.claude/skills/
```

## Key Skills Overview

### Project Generators
- **flutter-init**: Interactive Flutter project generator with Clean Architecture, Riverpod 3.0, Drift, and domain-based templates (Todo/Habit/Note/Expense/Custom)
- **nextjs15-init**: Next.js 15 App Router project generator with ShadCN, Zustand, Tanstack Query, Drizzle ORM

### AI Engineering Loops
- **codex**: OpenAI Codex CLI wrapper with model selection, reasoning levels, and sandbox modes
- **codex-claude-loop**: Dual-AI loop where Claude plans/implements and Codex validates/reviews
- **codex-claude-cursor-loop**: Triple-AI loop adding Cursor to the workflow

### Content Creation
- **card-news-generator**: Creates 600x600 Instagram card series with solid color backgrounds
- **card-news-generator-v2**: Enhanced version with background image support and overlay controls
- **midjourney-cardnews-bg**: Generates Midjourney prompts for card backgrounds

### Development Tools
- **code-changelog**: Auto-generates markdown documentation of code changes with HTML viewer (localhost:4000)
- **web-to-markdown**: Converts web pages to markdown with 3 modes (normal/AI-optimized/dual) and dynamic content support via Playwright
- **meta-prompt-generator**: Creates structured custom slash commands with parallel processing
- **prompt-enhancer**: Transforms simple requests into detailed requirements based on project context
- **landing-page-guide**: Framework for creating high-conversion landing pages (11 essential elements)

## Common Development Workflows

### Creating a New Skill
1. Create directory in `skills/[skill-name]/`
2. Add `SKILL.md` with YAML frontmatter
3. Implement skill functionality
4. Add `README.md` for user documentation
5. Update main `README.md` with skill entry
6. Test locally before distribution

### Updating Skills
1. Make changes to skill files
2. Update version in `CHANGELOG` section of main README.md
3. For NPM distribution: Follow versioning guide in `SKILL_DISTRIBUTION_GUIDE.md`
4. Test changes locally before publishing

### Testing Skills Locally
```bash
# Copy to user skills
cp -r skills/[skill-name] ~/.claude/skills/

# Or to project skills
cp -r skills/[skill-name] ./.claude/skills/

# Verify in Claude Code
/skills
```

## Important Implementation Details

### Python-based Skills
Card news generators and related tools use:
- **PIL (Pillow)**: Image generation and manipulation
- **Cafe24Ssurround font**: Bundled with skills for multilingual text support
- Canvas size: 600x600 pixels (Instagram optimized)

### Web-to-Markdown Dynamic Content
Uses Playwright for JavaScript-rendered pages:
- Detects empty WebFetch results
- Falls back to browser automation
- Supports MCP Playwright or Node Playwright

### AI Loop Skills (Codex-Claude)
Key patterns:
1. **Planning**: Claude creates implementation plan
2. **Validation**: Codex reviews plan via `codex exec --sandbox read-only`
3. **Implementation**: Claude implements using Edit/Write tools
4. **Review**: Codex validates code
5. **Iteration**: Claude fixes issues, Codex re-validates
6. **Resume**: Use `codex exec resume --last` to continue sessions (inherits all settings)

### Flutter/Next.js Generators
Interactive flows:
1. Ask user for domain/preset selection
2. Generate project structure
3. Install dependencies
4. Generate code (build_runner for Flutter)
5. **CRITICAL**: Run `flutter analyze` and fix all errors before completion
6. Validate: 0-1 info-level issues only

## Version Management

Follow semantic versioning (major.minor.patch):
- **patch** (1.0.x): Bug fixes
- **minor** (1.x.0): New features (backward compatible)
- **major** (x.0.0): Breaking changes

Maintain CHANGELOG in README.md with format:
```markdown
## [1.x.0] - YYYY-MM-DD
### Added
- New feature descriptions
### Changed
- Modified feature descriptions
### Fixed
- Bug fix descriptions
```

## Quality Standards

### All Skills
- Include clear YAML frontmatter in SKILL.md
- Provide user-facing documentation in README.md
- Use progressive disclosure (keep SKILL.md concise, details in references/)
- Test before committing

### Code-Generating Skills
- Must pass `flutter analyze` (Flutter) or equivalent linters
- Use package imports (`package:app_name/...`) not relative paths
- Handle errors gracefully with user feedback
- Validate generated code automatically

### AI Loop Skills
- Always ask user for model/reasoning preferences via `AskUserQuestion`
- Default to `read-only` sandbox unless edits required
- Capture and summarize Codex output
- Use `codex exec resume --last` for continuing sessions

## Distribution Checklist

### Before Publishing to NPM
1. ✅ Test skill locally
2. ✅ Update README.md with new skill info
3. ✅ Add CHANGELOG entry
4. ✅ Verify SKILL.md frontmatter
5. ✅ Run `npm pack --dry-run` (if using NPM)
6. ✅ Update version number (package.json)
7. ✅ Commit and tag in git
8. ✅ Publish to NPM with `npm publish --access public`

### After Publishing
1. Test installation: `npx claude-plugins skills install @org/package/skill-name`
2. Verify skill appears in `/skills`
3. Test skill functionality
4. Update GitHub repository

## External References

- [Claude Code Documentation](https://docs.claude.com/en/docs/claude-code)
- [NPM Scoped Packages](https://docs.npmjs.com/about-scopes)
- [Semantic Versioning](https://semver.org/)
- [Keep a Changelog](https://keepachangelog.com/)
- [CodeDeck Platform](https://www.codedeck.kr) - Learn programming with card-based content

## Notes

- Skills are designed for Claude Code marketplace distribution
- Focus on developer productivity and automation
- All skills support both personal and project-level installation
- The `.claude/skills/` directory contains NPM-installed skills (not in version control per `.gitignore`)
- Repository documentation may include multilingual content in user-facing README files
