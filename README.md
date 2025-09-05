# Cursor Rules Repository

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Docker](https://img.shields.io/badge/Docker-Required-blue)](https://www.docker.com/)
[![VS Code](https://img.shields.io/badge/VS%20Code-Required-blue)](https://code.visualstudio.com/)

## Why do I have this project?

For the last few weeks I was using Cursor daily, and I like it very much. Along the journey I started creating rules, that I tried to copy from one project to the next, and ended up making a bit of a mess with them.

The experience has been very good, but I am now at the point where I need to have a better system to manage them, and this is the first attempt.

Just a directory with the .cursor rules, where I can copy the last one and then update on every project as I go back to them.

Because this is not really a devcontainer project, I am not naming it as the other in the set, although I still have a devcontainer configured and ready to use. One of the things that happened on the last few weeks is that I offload more and more of the documentation to LLM tools, and the devcontainer is very handy for that.

## Project Structure

```markdown
├── cursor/
│   └── .cursor/
│       ├── settings.json          # VS Code extensions configuration
│       └── rules/                 # Cursor rules collection
│           ├── rule-template.md   # Template for new rules
│           ├── rules-storage.md   # Rules organization guidelines
│           └── [16 specialized rule files]
├── .devcontainer/                 # Development container configuration
├── scripts/                       # Utility scripts
└── README.md                      # This file
```

## Cursor Rules Collection

This repository contains a comprehensive collection of Cursor rules organized by category:

### Rule Categories

**Ansible Development** (5 rules)

- `ansible-linter-rules.md` - Linting standards and best practices
- `ansible-module-usage.md` - Proper module usage guidelines
- `ansible-project-structure.md` - Project organization and symlink handling
- `ansible-shell-best-practices.md` - Shell script best practices
- `ansible-vault-usage.md` - Vault management and security

**Code Quality & Review** (4 rules)

- `code-review-validation.md` - Comprehensive code review checklist
- `comprehensive-code-reviews.md` - Detailed review processes
- `file-integrity-validation.md` - File validation and integrity checks
- `rule-compliance-validation.md` - Rule adherence verification

**Documentation & Maintenance** (3 rules)

- `documentation-preservation.md` - Documentation update guidelines
- `git-sync-script-preservation.md` - Git synchronization best practices
- `markdown-formatting.md` - Markdown formatting standards

**Development Workflow** (4 rules)

- `debugging-and-troubleshooting.md` - Debugging methodologies
- `feature-preservation.md` - Feature maintenance guidelines
- `multi-session-development.md` - Multi-session development practices
- `rules-storage.md` - Rules organization and storage guidelines

### Rule Template System

Each rule follows a consistent structure defined in `rule-template.md`:

```markdown
# Rule Name

**Description**: A brief description of what the rule does.
**Trigger**: When the rule is triggered (e.g., onSave, onCommit).
**Action**: The action that the rule performs (e.g., format, lint).
**Details**: Any additional details or configuration options for the rule.
```

## Usage

### Copying Rules to New Projects

1. **Select relevant rules** from the `cursor/.cursor/rules/` directory
2. **Copy to your project**:

   ```bash
   # Copy specific rules
   cp cursor/.cursor/rules/ansible-*.md /path/to/new/project/.cursor/rules/
   
   # Copy all rules
   cp -r cursor/.cursor/rules/ /path/to/new/project/.cursor/
   ```

3. **Copy VS Code settings** (optional):

   ```bash
   cp cursor/.cursor/settings.json /path/to/new/project/.cursor/
   ```

### Adding New Rules

1. **Use the template**: Copy `rule-template.md` to create new rules
2. **Follow naming conventions**: Use kebab-case (e.g., `new-feature-rules.md`)
3. **Store in correct location**: Place in `cursor/.cursor/rules/`
4. **Update this README**: Add new rules to the appropriate category

### VS Code Integration

The `cursor/.cursor/settings.json` file contains a curated list of VS Code extensions optimized for development:

- **Ansible Development**: Red Hat Ansible, YAML support
- **Docker Integration**: Docker extension, container management
- **Git Tools**: GitLens, Git Graph, Git History
- **Code Quality**: ESLint, Prettier, Code Spell Checker
- **Documentation**: Markdown tools, table formatters, preview enhancements
- **Python Development**: Black formatter, IntelliCode

## Development Tools

The development container comes with several pre-installed tools and features:

1. **Docker Integration**

   - Microsoft Docker extension (`ms-azuretools.vscode-docker`)
   - Full Docker CLI support
   - Container management and debugging capabilities
   - Integrated Docker Desktop support

2. **Modern Shell Experience**

   - Starship prompt
   - Custom-configured prompt with Git status
   - Fast and responsive command-line interface
   - Configurable via `starship.toml` in the config directory

3. **JSON Tools**

   - `jq` command-line JSON processor
   - VS Code extensions for JSON:
     - Prettier (`esbenp.prettier-vscode`) for formatting
     - ESLint (`dbaeumer.vscode-eslint`) for linting
   - Helpful aliases:
     - `jsonlint`: Format and validate JSON
     - `jsonformat`: Pretty print JSON
     - `jsonvalidate`: Check JSON syntax
     - `jsonpretty`: Format JSON with nice output

4. **Additional VS Code Extensions**

   - Markdown linting (`DavidAnson.vscode-markdownlint`)
   - Remote Containers support (`ms-vscode-remote.remote-containers`)

## Contributing

When adding new rules:

1. **Follow the template structure** in `rule-template.md`
2. **Use descriptive names** with kebab-case
3. **Categorize appropriately** and update this README
4. **Test rules** in a sample project before committing
5. **Document usage** and provide examples when helpful

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
