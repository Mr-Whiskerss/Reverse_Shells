# CLAUDE.md - AI Assistant Guide for Reverse_Shells Repository

## Repository Overview

This repository is a curated collection of reverse shell code snippets and techniques for various programming languages and platforms. It serves as a quick reference for security professionals, penetration testers, and participants in Capture The Flag (CTF) competitions.

**Purpose**: Educational and authorized security testing only
**License**: GPL-3.0 (see LICENSE file)
**Primary Use Cases**:
- CTF challenges
- Authorized penetration testing engagements
- Security research
- Defensive security training

## Ethical Context & Important Guidelines

### Security Tool Repository
This repository contains dual-use security tools (reverse shells). When working with this codebase:

**ALLOWED Activities**:
- Adding new reverse shell techniques for educational purposes
- Improving documentation and clarity
- Fixing syntax errors or updating deprecated methods
- Adding security context and defensive detection methods
- Organizing and categorizing existing content
- Adding usage warnings and best practices

**PROHIBITED Activities**:
- Improving code for evasion of security controls
- Adding obfuscation techniques designed to bypass detection
- Creating tools for unauthorized access
- Removing attribution or license information
- Any modifications intended for malicious use

**Always Assume**: All work is for authorized security testing, CTF challenges, or defensive security research unless explicitly stated otherwise.

## Codebase Structure

### File Organization

The repository uses a **flat directory structure** with markdown documentation files:

```
/
├── README.md                          # Repository overview and credits
├── LICENSE                            # GPL-3.0 license
├── CLAUDE.md                          # This file - AI assistant guide
├── <Language> Reverse Shell.md        # Language-specific reverse shells
├── Netcat listener.md                 # Listener setup instructions
└── Shell.aspx                         # Actual shell implementation file
```

### File Naming Convention

**Pattern**: `<Technology/Language> Reverse Shell.md`

Examples:
- `Python Reverse Shell.md`
- `Bash Reverse Shell.md`
- `PHP Reverse Shells.md` (note: plural when multiple variants)
- `Powershell Reverse Shell.md`
- `Node.js Reverse Shell.md`

**Key Points**:
- Always use title case for language/technology names
- Include spaces (not underscores or hyphens) in filenames
- Use `.md` extension for documentation
- Keep names descriptive and consistent with existing files

### Current Technologies Covered

1. **Scripting Languages**: Python, PHP, Perl, Ruby, Node.js
2. **Shell/Command Line**: Bash, Netcat, Telnet, Curl
3. **Windows**: PowerShell, ASP
4. **Web Technologies**: JSP, WAR
5. **Compiled Languages**: Golang
6. **Special Files**: Shell.aspx (actual shell implementation)

## Content Format & Standards

### Markdown Structure

Each reverse shell documentation file follows this pattern:

```markdown
### <Technology Name> Reverse Shell

[Optional: Version or variant header]
## <Version/Variant Name>

```
<code snippet>
```

[Additional context or notes]
```

**Example Structure**:
```markdown
### Python Reverse Shell

## Python 2.7
```
python -c 'import socket...'
```

### Python3
```
python3 -c 'import socket...'
```
```

### Code Block Standards

1. **Always use code fences**: Triple backticks (```) for all code
2. **Language specification**: Optional but recommended for syntax highlighting
3. **IP Placeholder Format**: Use one of these patterns:
   - `ATTACKING-IP` or `ATTACKER-IP` (uppercase, hyphenated)
   - `10.0.0.1`, `10.10.10.10` (example IPs in private ranges)
4. **Port Placeholder Format**: Common ports or `<PORT>` placeholder
   - Common: 80, 443, 1234, 4444, 8000, 9001
5. **Indentation**: No specific requirements; preserve original formatting

### Documentation Requirements

When adding or modifying content:

1. **Headers**: Use proper markdown hierarchy (###, ##, etc.)
2. **Code Attribution**: If copying from external sources, credit in README.md sources section
3. **Variants**: Group related techniques under the same file
4. **Comments**: Add inline comments for complex one-liners when helpful
5. **Testing Status**: No requirement to verify all shells work (reference collection)

## Development Workflow

### Git Workflow

**Branch Naming**:
- Feature branches should follow: `claude/claude-md-<session-id>`
- Always develop on designated feature branches
- Never push directly to main/master without explicit permission

**Commit Messages**:
- Use descriptive commit messages that explain the change
- Recent examples from history:
  - "Create Curl_Reverse_Shell.md"
  - "Update Python Reverse Shell.md"
  - "Update README.md"
- Format: `<Action> <filename or feature>`
- Actions: Create, Update, Add, Fix, Remove, Refactor

**Git Commands**:
```bash
# Always use -u flag when pushing new branches
git push -u origin <branch-name>

# Fetch specific branches
git fetch origin <branch-name>

# Create commits with descriptive messages
git commit -m "Add new Rust reverse shell examples"
```

### Making Changes

#### Adding a New Reverse Shell

1. **Create new markdown file** with proper naming convention
2. **Structure content** following existing patterns
3. **Add code examples** with proper placeholders
4. **Test formatting** (markdown rendering)
5. **Update README.md** if adding new sources
6. **Commit and push** to feature branch

Example workflow:
```bash
# Create new file (use Write tool)
# Add content following standards
git add "Rust Reverse Shell.md"
git commit -m "Add Rust reverse shell examples"
git push -u origin claude/feature-branch
```

#### Updating Existing Content

1. **Read the file first** using Read tool
2. **Make targeted changes** using Edit tool
3. **Preserve existing formatting** and structure
4. **Maintain consistency** with placeholders (don't mix ATTACKING-IP and 10.0.0.1)
5. **Commit with clear message** describing the update

### Common Tasks

**Task: Add a new reverse shell technique**
```
1. Determine appropriate file (existing or new)
2. Read existing file if updating
3. Add new section with proper headers
4. Include code in fenced blocks
5. Use standard IP/port placeholders
6. Commit with descriptive message
```

**Task: Fix syntax error**
```
1. Read the file containing the error
2. Use Edit tool to fix the specific code
3. Preserve surrounding content
4. Commit with "Fix syntax error in <filename>"
```

**Task: Reorganize content**
```
1. Read all relevant files
2. Plan new organization structure
3. Make changes preserving all content
4. Update any cross-references
5. Commit with detailed message explaining reorganization
```

## Key Conventions for AI Assistants

### Code Analysis Protocol

When working with reverse shell code:

1. **Never enhance obfuscation**: Do not make code harder to detect
2. **Never improve evasion**: Do not add techniques to bypass security controls
3. **Analysis is permitted**: Can explain what code does
4. **Documentation is permitted**: Can add comments explaining behavior
5. **Syntax fixes are permitted**: Can fix broken code
6. **Organization is permitted**: Can reorganize for clarity

### File Operations

**Reading Files**:
- Always read existing files before editing
- Use Read tool for viewing content
- Check multiple files to understand patterns

**Creating Files**:
- Use Write tool for new files
- Follow naming conventions strictly
- Match formatting of existing files

**Editing Files**:
- Use Edit tool with exact string matching
- Preserve indentation and formatting
- Make minimal necessary changes

### Search and Navigation

**Finding Content**:
- Use Glob for file pattern matching: `**/*.md`
- Use Grep for content search: search for specific terms
- Read README.md for overview and sources

**Common Search Patterns**:
```bash
# Find all markdown files
Glob: "*.md"

# Find specific language references
Grep: pattern="python.*reverse" glob="*.md"

# Find all IP placeholders
Grep: pattern="ATTACKING-IP|ATTACKER-IP" output_mode="content"
```

### Response Guidelines

When assisting with this repository:

1. **Acknowledge security context**: Recognize this is for authorized use
2. **Maintain ethical boundaries**: Refuse to enhance malicious capabilities
3. **Focus on organization**: Prioritize clarity and documentation
4. **Preserve attribution**: Keep source credits intact
5. **Be educational**: Explain techniques when analyzing code
6. **Stay concise**: Match the repository's straightforward style

### Markdown Best Practices

1. **Consistent headers**: Match existing header levels
2. **Code fences**: Always use triple backticks
3. **Spacing**: Maintain blank lines between sections
4. **Lists**: Use `*` for unordered lists (match existing style)
5. **Links**: Use markdown link format `[text](url)`

## Repository Maintenance

### Quality Standards

- **Accuracy**: Code should be syntactically correct when possible
- **Clarity**: Use clear headers and organization
- **Completeness**: Include variations when relevant
- **Attribution**: Credit sources appropriately
- **Consistency**: Match existing formatting and conventions

### Common Maintenance Tasks

1. **Update deprecated syntax**: Language versions change over time
2. **Add new techniques**: Security landscape evolves
3. **Improve organization**: Group related techniques
4. **Fix broken code**: Syntax errors or typos
5. **Enhance documentation**: Add context or warnings
6. **Update README**: Keep sources and description current

### Testing Considerations

- This is a **reference collection**, not production code
- Not all shells are tested or guaranteed to work
- Variations exist for different environments and restrictions
- Some code may be intentionally obfuscated (e.g., Windows Python example)
- Focus on preservation and documentation rather than functional testing

## Sources and Attribution

The repository aggregates content from multiple sources:

1. **highon.coffee** - Reverse shell cheat sheet
2. **qazeer.io** - Security notes
3. **pentestmonkey.net** - Reverse shell resources

When adding new content:
- Credit the original source
- Add to README.md sources section if new
- Preserve any existing attribution comments
- Follow GPL-3.0 license requirements

## File-by-File Reference

### Documentation Files

| File | Description | Key Variants |
|------|-------------|--------------|
| `README.md` | Repository overview, image, sources | N/A |
| `Python Reverse Shell.md` | Python 2.7, Python 3, Windows Python | 3 major variants |
| `Bash Reverse Shell.md` | Traditional bash, encoded, MSFVenom | Multiple approaches |
| `PHP Reverse Shells.md` | Basic shell, one-liners, base64, MSFVenom | 4+ variants |
| `Netcat Reverse Shell.md` | Various netcat syntaxes | 5+ examples |
| `Netcat listener.md` | How to set up listener | Setup instructions |
| `Powershell Reverse Shell.md` | Windows PowerShell techniques | 4 options |
| `Node.js Reverse Shell.md` | JavaScript reverse shell | Single example |
| `Perl Reverse Shell.md` | Perl-based shells | Multiple variants |
| `Ruby Reverse Shell.md` | Ruby reverse shell | Ruby examples |
| `ASP Reverse Shell.md` | ASP shells | ASP variants |
| `JSP Reverse Shell.md` | Java Server Pages | JSP examples |
| `WAR Reverse Shell.md` | Web Archive shells | WAR format |
| `Goland Reverse Shell.md` | Go language shells | Go examples |
| `Telnet Reverse Shell.md` | Telnet-based shells | Telnet variants |
| `Curl_Reverse_Shell.md` | cURL-based shells | cURL examples |

### Implementation Files

| File | Description |
|------|-------------|
| `Shell.aspx` | Actual ASP.NET shell implementation (15KB) |

## Quick Reference Commands

### For AI Assistants Working on This Repo

```bash
# View repository structure
ls -la

# Check current branch
git branch

# View recent commits
git log --oneline -10

# Find all markdown files
find . -name "*.md" -type f

# Search for specific content
grep -r "ATTACKING-IP" --include="*.md"

# Check git status
git status

# Stage and commit changes
git add <filename>
git commit -m "Descriptive message"
git push -u origin <branch-name>
```

## Summary for AI Assistants

**What This Repo Is**:
- Educational reverse shell reference collection
- Quick lookup for CTF and authorized pentesting
- Organized by language/platform
- GPL-3.0 licensed security research resource

**What AI Assistants Should Do**:
- Analyze and explain code behavior
- Organize and improve documentation
- Fix syntax errors and formatting
- Add new techniques with proper attribution
- Maintain consistent structure and naming
- Follow git workflow and branch conventions

**What AI Assistants Should NOT Do**:
- Enhance evasion or obfuscation techniques
- Remove security warnings or ethical context
- Modify code for detection bypass
- Use content for unauthorized access
- Ignore attribution requirements
- Push directly to main without permission

**Key Success Factors**:
1. Understand the security/educational context
2. Maintain consistency with existing patterns
3. Follow naming and formatting conventions
4. Preserve attribution and licensing
5. Use proper git workflow
6. Stay within ethical boundaries
7. Prioritize clarity and organization

---

*This guide is maintained for AI assistants working with the Reverse_Shells repository. Last updated: 2025-12-07*
