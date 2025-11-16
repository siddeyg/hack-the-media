# Project Architecture - Hack the Media

**Last Updated:** 2025-11-16

---

## Overview

Hack the Media is a documentation-only project with a deliberately simple architecture. This document explains the organizational structure, content hierarchy, and design principles.

## Project Type

**Category:** Educational Documentation
**Format:** Markdown
**Dependencies:** None
**Build Requirements:** None

## Directory Structure

```
hack-the-media/
├── README.md                          # General media literacy guide
├── software-engineers-media-guide.md  # Tech industry specific guide
├── financial-media-guide.md           # Finance/investment guide
├── contributions.md                   # Contribution guidelines
├── contributor_code.md                # Code of Conduct
├── claude.md                          # Project analysis
└── docs/                              # Extended documentation
    ├── INDEX.md                       # Documentation index/navigation
    ├── COMMAND_REFERENCE.md           # Git workflow commands
    ├── ARCHITECTURE.md                # This file
    ├── CONTENT_GUIDELINES.md          # Writing standards
    ├── EXAMPLES.md                    # Example library
    └── GERMAN_ANALYSIS.md             # German language analysis
```

## Content Hierarchy

### Level 1: Core Content Guides
These are the main educational resources that readers consume:

- **README.md** (General Guide)
  - Primary entry point
  - Universal media manipulation tactics
  - Platform-agnostic analysis
  - Target: General public

- **software-engineers-media-guide.md**
  - Tech industry focus
  - Developer-specific manipulation
  - Target: Software engineers, CTOs, tech professionals

- **financial-media-guide.md**
  - Financial media focus
  - Investment decision-making
  - Target: Investors, traders, financial professionals

### Level 2: Meta Documentation
Documentation about the project itself:

- **claude.md** - Comprehensive project analysis
- **docs/ARCHITECTURE.md** - This document
- **docs/INDEX.md** - Navigation hub

### Level 3: Contributor Documentation
Resources for people contributing to the project:

- **contributions.md** - How to contribute
- **contributor_code.md** - Community standards
- **docs/COMMAND_REFERENCE.md** - Git workflows
- **docs/CONTENT_GUIDELINES.md** - Writing standards

### Level 4: Reference Documentation
Supplementary reference materials:

- **docs/EXAMPLES.md** - Catalog of examples
- **docs/GERMAN_ANALYSIS.md** - Translated content

## Information Flow

```
Reader Entry Points:
├── General Public → README.md
├── Tech Professionals → software-engineers-media-guide.md
├── Investors → financial-media-guide.md
└── Contributors → contributions.md → docs/COMMAND_REFERENCE.md

Cross-References:
├── All guides link to each other
├── Guides link to specific sections within each other
└── Examples are shared across guides
```

## Content Organization Pattern

Each main content guide follows this structure:

```
1. Background/Context
   └── Explains the domain and why it matters

2. General Observations
   └── Core principles and concepts

3. Specific Hacks/Tactics
   ├── Platform/Medium 1
   ├── Platform/Medium 2
   └── Platform/Medium N

4. Potential Antibodies
   └── Defensive strategies and critical thinking tools

5. References/Links
   └── External sources and examples
```

## Design Principles

### 1. Simplicity
- Pure markdown (no HTML, no JavaScript)
- No external dependencies
- No build process
- Text-editor friendly

**Rationale:** Maximizes longevity, accessibility, and maintainability

### 2. Portability
- Platform-agnostic content
- Works on any device
- No special viewers required
- Git-based version control

**Rationale:** Ensures wide distribution and forking

### 3. Modularity
- Each guide is self-contained
- Guides can be read independently
- Cross-references for deeper exploration

**Rationale:** Allows readers to start anywhere relevant to them

### 4. Evidence-Based
- Real-world examples with citations
- Links to primary sources
- Dated, specific instances
- Academic references

**Rationale:** Builds credibility and enables verification

### 5. Actionable
- Every problem paired with solution
- Concrete questions to ask
- Mental models to apply
- Community actions to take

**Rationale:** Empowers readers, not just informs them

### 6. Non-Partisan
- Avoids political alignment
- Focuses on mechanisms, not ideology
- Examples across political spectrum
- Structural analysis over blame

**Rationale:** Maximizes audience reach and credibility

## Content Types

### Conceptual Content
Explains ideas and frameworks:
- Economic incentives
- Psychological mechanisms
- Systemic structures
- Platform dynamics

### Tactical Content
Documents specific manipulation techniques:
- Astroturfing methods
- Upvoting rings
- Access journalism
- Content marketing

### Defensive Content
Provides protection strategies:
- Questions to ask
- Red flags to watch for
- Mental models
- Community actions

### Reference Content
Supporting materials:
- Real-world examples
- Citations and sources
- Command references
- Glossaries

## Technical Stack

### Core Technology
- **Format:** GitHub-flavored Markdown (.md)
- **Version Control:** Git
- **Hosting:** GitHub Pages / Repository
- **Rendering:** Any markdown viewer

### No Dependencies
- ❌ No npm/package.json
- ❌ No Python/requirements.txt
- ❌ No Ruby/Gemfile
- ❌ No build tools (webpack, gulp, grunt, etc.)
- ❌ No testing frameworks
- ❌ No CI/CD pipelines
- ❌ No deployment scripts

### Development Tools (Optional)
Contributors can use any tools they prefer:
- Any text editor (vim, VSCode, Sublime, etc.)
- Any markdown previewer
- Any git client
- Any operating system

## Scalability Model

### Content Scalability
New content is added by:
1. Creating new .md files for new domains
2. Expanding existing guides with new sections
3. Adding examples to existing sections
4. Creating new documentation types

### No Technical Scaling Needed
Since this is static content:
- No server infrastructure
- No database
- No API
- No performance optimization needed

### Community Scalability
Project scales through:
- Distributed contribution (fork & PR model)
- Clear contribution guidelines
- Code of Conduct
- Git-based collaboration

## File Naming Conventions

### Content Guides
Format: `{domain}-media-guide.md` or descriptive name
Examples:
- `software-engineers-media-guide.md`
- `financial-media-guide.md`
- `README.md` (general guide)

### Documentation Files
Format: `UPPERCASE.md` for meta-documentation
Examples:
- `INDEX.md`
- `COMMAND_REFERENCE.md`
- `ARCHITECTURE.md`

### Translation Files
Format: `{LANGUAGE}_ANALYSIS.md` or `{document-name}.{lang}.md`
Examples:
- `GERMAN_ANALYSIS.md`
- `README.de.md` (future)

## Link Structure

### Internal Links
```markdown
[Link text](../relative/path/to/file.md)
[Section link](README.md#section-heading)
```

### External Links
```markdown
[Link text](https://example.com)
```

### Best Practices
- Use relative paths for internal links
- Link to specific sections with anchors
- Include descriptive link text
- Verify links regularly

## Maintenance Model

### Content Maintenance
- Add new examples as they emerge
- Update broken links
- Refine explanations based on feedback
- Expand with new domains

### Community Maintenance
- Review and merge pull requests
- Respond to issues
- Update Code of Conduct as needed
- Moderate discussions

### No Technical Maintenance
Since there are no dependencies:
- No security patches
- No framework upgrades
- No compatibility issues
- No build system updates

## Extension Points

### New Content Types
Easy to add:
- New domain-specific guides
- Deep-dive case studies
- FAQ sections
- Glossaries
- Reading lists

### New Features
Possible additions:
- Infographics (as image files)
- Video content (linked)
- Interactive tools (separate subdomain/repo)
- Translations (new .md files)

### Integration Points
Can integrate with:
- GitHub Pages (hosting)
- Jekyll/Hugo (static site generation)
- Gitbook (book format)
- Translation platforms (Crowdin, etc.)

## Quality Assurance

### Content Quality
Maintained through:
- Peer review (pull requests)
- Citation verification
- Example validation
- Community feedback

### Technical Quality
Ensured by:
- Markdown linting (optional)
- Link checking (manual/automated)
- Spell checking
- Grammar review

### No Automated Testing
Not needed because:
- No code to test
- No builds to validate
- No deployments to verify

## Future Architecture Considerations

### If the Project Grows
Potential needs:
1. **Static Site Generator** (Jekyll, Hugo)
   - Better navigation
   - Search functionality
   - Theming

2. **Translation Management**
   - i18n structure
   - Language switching
   - Translation coordination

3. **Interactive Elements**
   - Separate repo/subdomain
   - Lightweight JavaScript tools
   - Self-assessment quizzes

4. **Content Management**
   - Automated link checking
   - Citation management
   - Example database

### Principles to Maintain
Even with growth:
- Keep core content in markdown
- Maintain git-based workflow
- Avoid unnecessary complexity
- Preserve accessibility
- Ensure long-term readability

## Conclusion

The architecture of Hack the Media is deliberately minimal. This is not a weakness but a strength:

- **Longevity:** Markdown files will be readable in 50 years
- **Accessibility:** Works on any device, any platform
- **Maintainability:** No technical debt, no deprecation cycles
- **Contribution:** Low barrier to entry for contributors
- **Focus:** Complexity in content, not technology

This architecture supports the project's core mission: delivering high-quality media literacy education in the most accessible format possible.

---

*This architecture documentation is maintained as part of the Hack the Media project. Last updated: 2025-11-16*
