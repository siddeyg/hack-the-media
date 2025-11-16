# Content Guidelines - Hack the Media

**Version:** 1.0
**Last Updated:** 2025-11-16

---

## Purpose

This document establishes writing standards and content guidelines for all Hack the Media documentation. Following these guidelines ensures consistency, quality, and accessibility across all guides.

---

## Table of Contents

1. [Core Principles](#core-principles)
2. [Writing Style](#writing-style)
3. [Content Structure](#content-structure)
4. [Citation Standards](#citation-standards)
5. [Example Guidelines](#example-guidelines)
6. [Language and Tone](#language-and-tone)
7. [Markdown Formatting](#markdown-formatting)
8. [Revision Process](#revision-process)

---

## Core Principles

### 1. Evidence-Based
**All claims must be supported by evidence.**

✅ **Good:**
> In 2006, Jim Cramer openly described market manipulation tactics in an interview with TheStreet.com [link to source].

❌ **Bad:**
> Financial media personalities often manipulate markets.

**Requirements:**
- Link to primary sources when possible
- Include dates for time-specific claims
- Provide multiple sources for controversial claims
- Distinguish between documented facts and analysis

### 2. Non-Partisan
**Focus on mechanisms, not political alignment.**

✅ **Good:**
> Media outlets across the political spectrum use selective fact presentation to support their preferred narratives.

❌ **Bad:**
> Liberal/conservative media lies to push their agenda.

**Requirements:**
- Include examples from diverse political perspectives
- Avoid loaded political language
- Focus on structural incentives, not ideology
- Explain mechanisms that transcend partisanship

### 3. Actionable
**Provide defensive strategies, not just problems.**

✅ **Good:**
> **Potential Antibody:** When reading financial news, ask: "Does the reporter have access to this company's executives? Could losing that access influence their coverage?"

❌ **Bad:**
> Financial journalism is biased.

**Requirements:**
- Every "hack" should have corresponding "antibodies"
- Provide specific questions to ask
- Offer mental models to apply
- Suggest concrete actions

### 4. Nuanced
**Acknowledge complexity and avoid absolutism.**

✅ **Good:**
> Access journalism creates subtle incentives for favorable coverage, though individual reporters may consciously resist these pressures.

❌ **Bad:**
> All reporters who get exclusive access are corrupt.

**Requirements:**
- Distinguish intentional from unintentional bias
- Acknowledge exceptions
- Explain gradations and contexts
- Avoid conspiracy thinking

### 5. Accessible
**Write for general audiences without sacrificing accuracy.**

✅ **Good:**
> "P-hacking" refers to testing many strategies and reporting only the successful ones, creating an illusion that the success was predictable.

❌ **Bad:**
> Statistical overfitting through multiple hypothesis testing invalidates inferential claims.

**Requirements:**
- Define technical terms on first use
- Use concrete examples to illustrate abstract concepts
- Avoid unnecessary jargon
- Provide context for specialized knowledge

---

## Writing Style

### Voice and Perspective

**Use second person ("you") for engagement:**
```markdown
When you see a viral social media story, ask yourself...
```

**Use first person plural ("we") for shared experience:**
```markdown
We all have confirmation bias. The question is how we manage it.
```

**Avoid passive voice when possible:**
- ✅ "Media outlets prioritize engagement"
- ❌ "Engagement is prioritized by media outlets"

### Sentence Structure

**Prefer shorter sentences for clarity:**
- Maximum ~25 words for complex ideas
- Vary sentence length for readability
- Break up long sentences with punctuation or separate sentences

**Use active constructions:**
- ✅ "Algorithms amplify outrage content"
- ❌ "Outrage content is amplified by algorithms"

### Paragraph Length

**Keep paragraphs focused:**
- 3-5 sentences for conceptual paragraphs
- 1-2 sentences for emphasis or transition
- Break up long blocks of text

### Headings

**Use descriptive, specific headings:**
- ✅ "How Venture Capital Influences Tech Media"
- ❌ "VC Stuff"

**Follow hierarchy:**
- `#` for document title
- `##` for major sections
- `###` for subsections
- `####` for detailed breakdowns (use sparingly)

---

## Content Structure

### Opening Pattern

**Start with context, then specifics:**

```markdown
## [Topic]

[1-2 sentences explaining why this matters]

[2-3 sentences providing background/context]

[Transition to specific mechanisms]
```

**Example:**
```markdown
## Access Journalism

Access journalism occurs when reporters depend on exclusive access to sources, creating incentives to provide favorable coverage. This dynamic is particularly strong in tech, politics, and finance, where information access can make or break a journalist's career.

The mechanism is subtle but powerful...
```

### Body Structure

**Use the "Problem → Mechanism → Example → Antibody" pattern:**

1. **Identify the problem/hack**
2. **Explain how it works**
3. **Provide specific examples**
4. **Offer defensive strategies**

### Closing Pattern

**End sections with actionable takeaways:**
- Summary of key points
- Specific antibodies
- Links to related sections
- Questions for reflection

---

## Citation Standards

### External Links

**Format:**
```markdown
[Descriptive link text](https://url.com)
```

**Examples:**
- ✅ `[Jim Cramer's 2006 interview about market manipulation](https://example.com)`
- ❌ `[click here](https://example.com)`
- ❌ `[link](https://example.com)`

**Requirements:**
- Link text should describe the destination
- Prefer HTTPS URLs
- Check links before committing
- Use archive.org links for at-risk content

### Internal Links

**Format:**
```markdown
[Section name](README.md#section-heading)
```

**Example:**
```markdown
See the [Access Journalism section](README.md#access-and-pr) for more details.
```

**Requirements:**
- Use relative paths
- Include file extension (.md)
- Use anchor links for specific sections
- Verify anchors match heading text (lowercase, hyphens for spaces)

### Source Attribution

**For specific claims:**
```markdown
According to a 2018 study in Science, false news spreads faster than true news on social media [link].
```

**For examples:**
```markdown
In 2015, the New York Times published 30+ articles about Cecil the Lion [link to analysis], while covering ongoing human rights violations minimally.
```

**For quotes:**
```markdown
As Jim Cramer admitted in a 2006 interview: "What's important when you're in that hedge fund mode is to not do anything remotely truthful" [link].
```

---

## Example Guidelines

### Selecting Examples

**Good examples are:**
- **Well-documented:** Multiple independent sources
- **Specific:** Include dates, names, details
- **Illustrative:** Clearly demonstrate the concept
- **Diverse:** Span different domains, time periods, political perspectives
- **Relevant:** Still meaningful to current readers

**Avoid:**
- Obscure cases without clear documentation
- Highly partisan examples without balance
- Outdated examples readers can't relate to
- Examples that require extensive context

### Documenting Examples

**Required elements:**
```markdown
### Example Name

**Description:** [What happened]

**Timeline:** [When it occurred]

**Why it illustrates [concept]:** [Connection to the hack being discussed]

**Source:** [Link to documentation]
```

**Optional elements:**
- Outcome/impact
- Follow-up developments
- Related examples
- Lessons learned

### Example Placement

**Within guides:**
- Place examples immediately after explaining the concept
- Use examples to introduce concepts when compelling
- Group related examples together
- Link to the Examples Library for details

**In Examples Library:**
- Provide full documentation
- Include multiple sources
- Explain broader context
- Connect to multiple guide sections

---

## Language and Tone

### Tone Guidelines

**Be informative, not preachy:**
- ✅ "This pattern suggests..."
- ❌ "You must understand that..."

**Be respectful, not condescending:**
- ✅ "Many people unknowingly..."
- ❌ "People are too stupid to..."

**Be confident, not absolute:**
- ✅ "Evidence suggests..." / "This typically..."
- ❌ "This always..." / "It's impossible that..."

**Be engaging, not sensational:**
- ✅ "This case reveals a troubling pattern..."
- ❌ "SHOCKING: The truth they don't want you to know!"

### Words to Avoid

**Absolutes:**
- ❌ Always, never, all, none, impossible, certainly
- ✅ Often, rarely, many, few, unlikely, probably

**Loaded terms:**
- ❌ Fake news (use "false information" or "misinformation")
- ❌ Mainstream media (use "major outlets" or specific names)
- ❌ Sheeple, sheep, brainwashed
- ✅ Specific, neutral descriptions

**Conspiracy language:**
- ❌ "The media doesn't want you to know..."
- ❌ "They're trying to..."
- ✅ "Media outlets prioritize... because..."

### Inclusive Language

**Use gender-neutral language:**
- ✅ "they/them" for singular unknown person
- ✅ "reporter/journalist" not "newsman"
- ✅ "engineers" not "guys in tech"

**Avoid assumptions about audience:**
- ✅ "Some readers may..."
- ❌ "As Americans, we..."

**Be globally aware:**
- ✅ "In the United States..." (when location-specific)
- ❌ Assuming U.S. context is universal

---

## Markdown Formatting

### Basic Formatting

**Bold for emphasis:**
```markdown
**This is important**
```
Use sparingly for key terms and critical points.

**Italics for subtle emphasis:**
```markdown
*This adds nuance*
```
Use for technical terms on first introduction, book titles, or mild emphasis.

**Lists for clarity:**
```markdown
- Unordered lists for items without hierarchy
- Bullet points for related ideas
- Keep items parallel in structure

1. Ordered lists for sequential steps
2. Numbered for prioritized items
3. Maintain consistent style
```

### Code and Quotes

**Inline code for technical terms:**
```markdown
The `algorithm` determines what you see.
```

**Blockquotes for quotations:**
```markdown
> This is a quotation from a source.
> — Attribution (optional)
```

**Not for emphasis:**
❌ Don't use blockquotes just to make text stand out

### Links and Images

**Link format:**
```markdown
[Descriptive text](URL)
```

**Image format:**
```markdown
![Alt text description](image.png)
```

**Requirements:**
- Always include alt text for accessibility
- Use descriptive link text
- Verify all links before committing

### Tables

**Use for structured data:**
```markdown
| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Data 1   | Data 2   | Data 3   |
```

**Keep simple:**
- Maximum 4-5 columns for readability
- Use for comparison and reference
- Include header row
- Align with pipes for source readability

### Line Breaks and Spacing

**Between paragraphs:**
```markdown
First paragraph.

Second paragraph (blank line between).
```

**Between sections:**
```markdown
## Section One

Content here.

---

## Section Two

New content.
```

**For readability:**
- One blank line between paragraphs
- Two blank lines (or horizontal rule) between major sections
- No trailing whitespace

---

## Revision Process

### Self-Review Checklist

Before submitting changes, verify:

**Content Quality:**
- [ ] All claims have sources
- [ ] Examples are well-documented
- [ ] Technical terms are defined
- [ ] Antibodies are provided for hacks
- [ ] Tone is appropriate

**Structure:**
- [ ] Headings follow hierarchy
- [ ] Sections flow logically
- [ ] Cross-references are accurate
- [ ] Content fits guide's scope

**Writing Quality:**
- [ ] Sentences are clear and concise
- [ ] Paragraphs are focused
- [ ] Active voice is used
- [ ] Grammar and spelling are correct

**Technical:**
- [ ] Markdown renders correctly
- [ ] Links are valid
- [ ] Internal links use correct paths
- [ ] Images have alt text (if applicable)

### Peer Review

**When reviewing others' contributions:**

**Be constructive:**
- Suggest improvements, don't just criticize
- Explain why changes would help
- Acknowledge good work

**Check for:**
- Accuracy of claims and sources
- Adherence to these guidelines
- Consistency with existing content
- Quality of writing and clarity

**Focus on:**
- High-impact issues first (accuracy, clarity)
- Then medium issues (style, structure)
- Finally low-impact issues (minor wording)

### Responding to Feedback

**As a contributor:**
- Thank reviewers for their time
- Ask for clarification if needed
- Address substantive feedback
- Explain your reasoning when appropriate
- Be open to different perspectives

---

## Special Considerations

### Controversial Topics

**When addressing contentious issues:**

1. **Present multiple perspectives:**
   - Include examples from different sides
   - Acknowledge legitimate disagreements
   - Focus on mechanisms, not taking sides

2. **Be extra careful with sources:**
   - Use highly credible, verifiable sources
   - Include primary sources when possible
   - Acknowledge source limitations

3. **Separate facts from interpretation:**
   - Clearly distinguish what happened from why
   - Present interpretations as such
   - Avoid stating opinions as facts

### Evolving Stories

**For ongoing or recent events:**

1. **Include dates:**
   - "As of [date]..."
   - "According to [date] reporting..."

2. **Acknowledge uncertainty:**
   - "Initial reports suggest..."
   - "While details are still emerging..."

3. **Plan for updates:**
   - Note when information may change
   - Link to current sources
   - Consider adding update dates

### Sensitive Topics

**When discussing harm:**

1. **Be respectful:**
   - Focus on systems, not mocking individuals
   - Acknowledge real harm
   - Avoid exploitation of suffering

2. **Provide context:**
   - Explain why the topic matters
   - Acknowledge complexity
   - Include diverse perspectives

3. **Consider impact:**
   - Could this cause unnecessary harm?
   - Is this example essential?
   - Are there better alternatives?

---

## Quick Reference

### Document Template

```markdown
# Document Title

[2-3 sentence introduction explaining purpose]

---

## Section One

[Context paragraph]

[Explanation paragraph]

[Example paragraph]

**Potential Antibodies:**
- Action item one
- Action item two

---

## Section Two

[Continue pattern...]

---

*Document footer with last updated date*
```

### Checklist for New Content

- [ ] Follows core principles (evidence-based, non-partisan, actionable, nuanced, accessible)
- [ ] Appropriate tone and language
- [ ] Proper citation format
- [ ] Clear structure
- [ ] Markdown renders correctly
- [ ] Self-reviewed
- [ ] Ready for peer review

---

## Getting Help

**Questions about these guidelines?**
- Open an issue on GitHub
- Ask in pull request comments
- Reference specific guideline sections

**Proposing changes to guidelines?**
- Submit a pull request
- Explain rationale
- Show examples

---

*These content guidelines are maintained as part of the Hack the Media project. Last updated: 2025-11-16*
