# Contributing to Engineering Vault

**Personal Knowledge Repository Guidelines**

---

## Overview

This is a personal knowledge repository designed for systematic knowledge preservation and organization. While primarily for personal use, these guidelines ensure consistency and quality as the knowledge base grows.

## Knowledge Capture Workflow

### Inbox System

All new knowledge assets should enter through the **inbox system**:

1. **Place in appropriate inbox subdirectory:**
   - `inbox/repos/` - New GitHub repositories
   - `inbox/prompts/` - Prompt templates and examples
   - `inbox/opportunities/` - OSS opportunities, bounties
   - `inbox/articles/` - Articles to read and process
   - `inbox/tools/` - New tools to evaluate
   - `inbox/architecture/` - Architecture patterns and designs
   - `inbox/certifications/` - Certification opportunities
   - `inbox/misc/` - Other knowledge assets

2. **Review and categorize:**
   - Assess knowledge value (P1, P2, P3)
   - Identify appropriate permanent location
   - Extract key insights and patterns
   - Determine preservation priority

3. **Organize and migrate:**
   - Move to appropriate permanent directory
   - Maintain original formatting and context
   - Add cross-references to related content

## Content Guidelines

### File Naming Conventions

- Use kebab-case for file names: `kafka-setup-guide.md`
- Use descriptive, action-oriented names
- Include context when relevant: `pyspark-optimization-techniques.md`
- Use consistent date formats for time-sensitive content

### Content Structure

Each knowledge asset should include:

1. **Source Attribution** - Original source file and repository
2. **Migration Date** - When the content was migrated
3. **Knowledge Type** - Category of knowledge (tutorial, research, pattern, etc.)
4. **Priority Level** - P1, P2, or P3 classification
5. **Knowledge Value** - Subjective value score (0-10)
6. **Original Content** - Full content preservation without summarization

### Quality Standards

- **Accuracy:** All technical content should be accurate and tested
- **Context:** Include sufficient context for future reference
- **Attribution:** Credit original sources and maintain references
- **Completeness:** Preserve complete information, not just summaries
- **Organization:** Logical structure with clear navigation

## Directory Organization

### Adding New Subdirectories

When creating new subdirectories:

1. Follow existing naming conventions (kebab-case)
2. Create a README.md explaining the subdirectory purpose
3. Update the main README with the new structure
4. Update 00_INDEX.md with navigation links
5. Maintain consistent depth (max 4 levels)

### Cross-References

Create internal links between related content:

```markdown
See [Kafka Setup Guide](data-engineering/kafka/setup-guide.md) for detailed configuration
Related: [PySpark Optimization](data-engineering/pyspark/optimization.md)
```

## Knowledge Prioritization

### Priority Levels

**P1 (Must Preserve):**
- Core technical knowledge and patterns
- Unique implementations and architectures
- Active OSS contribution work
- Publication-ready content
- Critical career documentation

**P2 (Valuable):**
- Process documentation and workflows
- Strategic planning and analysis
- Optimization strategies
- Learning materials and guides

**P3 (Optional):**
- Alternative approaches and variations
- Platform-specific tactics
- Secondary strategies
- Reference material

## Maintenance Practices

### Regular Reviews

- **Weekly:** Process inbox items (30 minutes)
- **Monthly:** Review and update high-priority sections
- **Quarterly:** Assess structure and organization
- **Annually:** Complete knowledge audit and cleanup

### Quality Assurance

- Verify internal links work correctly
- Check for duplicate content
- Update outdated information
- Ensure consistent formatting
- Validate code examples and configurations

## Knowledge Extraction

### From External Sources

When extracting knowledge from external sources:

1. **Preserve attribution** - Credit original authors and sources
2. **Maintain context** - Keep original context and purpose
3. **Add value** - Include your own insights and applications
4. **Link back** - Provide links to original sources
5. **Respect licenses** - Follow content license requirements

### From Projects

When extracting knowledge from projects:

1. **Document patterns** - Focus on reusable patterns and approaches
2. **Explain decisions** - Capture the reasoning behind technical choices
3. **Include examples** - Provide concrete examples and use cases
4. **Note limitations** - Document known limitations and trade-offs
5. **Preserve context** - Maintain project-specific context

## Active Workspace Structure

### Writing Workspace
- `writing/airbyte/` - Airbyte community writing work
- `writing/percona/` - Percona publication opportunities
- `writing/draft-dev/` - Draft development work
- `writing/article-ideas/` - Article ideas and concepts

### OSS Workspace
- `oss/urllib3/` - urllib3 contribution work
- `oss/active-prs/` - Active pull requests
- `oss/merged-prs/` - Merged contributions
- `oss/contribution-notes/` - Contribution learnings
- `oss/opportunity-research/` - OSS opportunity analysis

### Career Workspace
- `career/portfolio/` - Portfolio development
- `career/resume/` - Resume optimization
- `career/interview-notes/` - Interview preparation
- `career/personal-brand/` - Personal branding strategies

## Collaboration

### Knowledge Sharing

While this is a personal repository, knowledge can be shared:

- Export specific sections for sharing
- Create public summaries of key learnings
- Share patterns and approaches with the community
- Contribute back to original projects when applicable

### External Contributions

If considering external contributions:

1. Ensure shared content is appropriately licensed
2. Remove personal or sensitive information
3. Maintain attribution for all sources
4. Focus on universally applicable knowledge
5. Follow community contribution guidelines

## Tools and Automation

### Recommended Tools

- **Markdown editors:** For consistent formatting
- **Link checkers:** To validate internal links
- **Search tools:** For content discovery
- **Backup systems:** For knowledge preservation

### Automation Opportunities

- Automated link checking
- Content validation scripts
- Duplicate detection
- Search index generation
- Backup and synchronization

## Troubleshooting

### Common Issues

**Broken Internal Links:**
- Use relative paths for internal links
- Test links after content moves
- Update cross-references when reorganizing

**Duplicate Content:**
- Search for similar content before adding
- Consolidate duplicate information
- Use cross-references instead of duplication
- Document consolidation decisions

**Organization Challenges:**
- Review structure quarterly
- Don't over-organize - keep it simple
- Use search for discovery
- Focus on high-value content

## Future Improvements

### Planned Enhancements

- Advanced search and filtering
- Automated knowledge extraction
- AI-assisted organization
- Version control for knowledge evolution
- Integration with external tools

### Feedback and Iteration

This is a living knowledge base. Guidelines and structure will evolve based on usage and needs. Regular reviews ensure the repository continues to serve its purpose effectively.

---

**Last Updated:** August 14, 2026
**Version:** 2.0 - Enhanced with active workspace structure
