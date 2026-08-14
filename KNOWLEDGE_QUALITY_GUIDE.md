# Knowledge Quality Guide

**Standards and conventions for knowledge quality and lifecycle management**

---

## Overview

This guide defines the quality standards, lifecycle stages, and tagging conventions for all knowledge assets in the engineering vault.

---

## Knowledge Lifecycle Stages

### 1. Draft
**Definition:** Initial capture, unprocessed knowledge
**Characteristics:**
- Minimal processing
- Basic capture template filled
- Not yet reviewed or categorized
- Located in inbox

**Tag:** `[DRAFT]`

**Actions:**
- Review and categorize
- Extract key insights
- Move to appropriate location
- Promote to Review stage

---

### 2. Review
**Definition:** Knowledge under review and evaluation
**Characteristics:**
- Categorized by domain
- Quality assessment in progress
- Value and relevance determined
- Not yet finalized

**Tag:** `[REVIEW]`

**Actions:**
- Complete quality assessment
- Extract and organize knowledge
- Add value and context
- Promote to Active or Final stage

---

### 3. Active
**Definition:** Knowledge actively used in current work
**Characteristics:**
- High relevance to current projects
- Regularly referenced and updated
- Part of active workspaces
- Dynamic and evolving

**Tag:** `[ACTIVE]`

**Actions:**
- Regular updates as work progresses
- Integration with active projects
- Continuous refinement
- Archive when work completes

---

### 4. Final
**Definition:** Knowledge finalized and integrated into permanent vault
**Characteristics:**
- Complete and organized
- Properly attributed
- Cross-referenced
- Stable and reference-quality

**Tag:** `[FINAL]`

**Actions:**
- Regular quality checks
- Update when outdated
- Maintain cross-references
- Archive if no longer relevant

---

### 5. Archived
**Definition:** Knowledge no longer relevant or superseded
**Characteristics:**
- Outdated or superseded
- No longer relevant to current work
- Preserved for historical reference
- Not actively maintained

**Tag:** `[ARCHIVED]`

**Actions:**
- Keep for historical reference
- Document reason for archival
- Remove from active indexes
- Delete if no historical value

---

## Tagging Convention

### Tag Format
Use square brackets at the beginning of file titles or within content:

```
[TAG] Knowledge Asset Title
```

### Tag Usage

#### In File Titles
```
[DRAFT] kafka-optimization-techniques.md
[REVIEW] urllib3-bytes-handling-research.md
[ACTIVE] airbyte-article-draft.md
[FINAL] kafka-spark-delta-tutorial.md
[ARCHIVED] old-architecture-pattern.md
```

#### In Content Headers
```markdown
# [FINAL] Kafka Spark Delta Tutorial

**Status:** [FINAL]
**Quality:** Production-ready
**Last Updated:** August 14, 2026
```

### Tag Combinations
Tags can be combined for clarity:

```
[ACTIVE][DRAFT] airbyte-article-in-progress.md
[REVIEW][P1] urllib3-contribution-analysis.md
[FINAL][HIGH-VALUE] kafka-streaming-patterns.md
```

---

## Quality Standards

### Draft Quality Standards
- ✅ Basic capture template filled
- ✅ Source attribution included
- ✅ Capture date recorded
- ✅ Brief description provided
- ✅ Relevance noted

### Review Quality Standards
- ✅ Categorized by domain
- ✅ Quality assessment completed
- ✅ Value and relevance determined
- ✅ Processing priority assigned
- ✅ Next action defined

### Active Quality Standards
- ✅ Complete and organized
- ✅ Properly attributed
- ✅ Cross-referenced with related content
- ✅ Regularly updated
- ✅ Integrated with active workspaces

### Final Quality Standards
- ✅ Comprehensive and complete
- ✅ Properly attributed with source
- ✅ Original formatting preserved
- ✅ Context and rationale included
- ✅ Cross-referenced with related content
- ✅ Professional presentation
- ✅ Accurate and current

### Archived Quality Standards
- ✅ Reason for archival documented
- ✅ Historical value noted
- ✅ Superseding content referenced
- ✅ Removed from active indexes
- ✅ Preserved if historical value exists

---

## Quality Assessment Criteria

### Value Assessment
**High Value (8-10):**
- Core technical knowledge and patterns
- Unique implementations and architectures
- Active OSS contribution work
- Publication-ready content
- Critical career documentation

**Medium Value (5-7):**
- Process documentation and workflows
- Strategic planning and analysis
- Optimization strategies
- Learning materials and guides

**Low Value (1-4):**
- Alternative approaches and variations
- Platform-specific tactics
- Secondary strategies
- Reference material

### Relevance Assessment
**High Relevance:**
- Aligns with current focus areas
- Directly applicable to current work
- Supports active projects
- Addresses current challenges

**Medium Relevance:**
- Related to focus areas but not immediate
- Potentially applicable in future
- Supports long-term goals
- General knowledge value

**Low Relevance:**
- Not aligned with current focus
- Not applicable to current or planned work
- Historical or reference only
- Low priority for current needs

### Quality Assessment
**High Quality:**
- Comprehensive and complete
- Well-organized and structured
- Accurate and current
- Professional presentation
- Clear and actionable

**Medium Quality:**
- Mostly complete
- Reasonably organized
- Generally accurate
- Acceptable presentation
- Somewhat actionable

**Low Quality:**
- Incomplete or partial
- Poorly organized
- Potentially inaccurate
- Unprofessional presentation
- Unclear or not actionable

---

## Quality Improvement Process

### Draft to Review
1. **Review content** for completeness and accuracy
2. **Categorize** by appropriate domain
3. **Assess value** and relevance
4. **Assign priority** for processing
5. **Define next action** for processing

### Review to Active/Final
1. **Extract key insights** and patterns
2. **Organize content** for clarity
3. **Add value** through context and applications
4. **Cross-reference** related content
5. **Update tag** to [ACTIVE] or [FINAL]

### Active to Final
1. **Complete work** or project
2. **Finalize content** with all updates
3. **Integrate** into permanent vault location
4. **Update cross-references**
5. **Update tag** to [FINAL]

### Final to Archived
1. **Assess relevance** - is it still needed?
2. **Identify superseding content** if applicable
3. **Document reason** for archival
4. **Remove from active indexes**
5. **Update tag** to [ARCHIVED]

---

## Quality Assurance Checklist

### Before Promoting to Final
- [ ] Content is complete and comprehensive
- [ ] Source attribution is included
- [ ] Original formatting is preserved
- [ ] Context and rationale are provided
- [ ] Cross-references are created
- [ ] Content is accurate and current
- [ ] Professional presentation
- [ ] Clear and actionable

### Before Archiving
- [ ] Reason for archival is documented
- [ ] Superseding content is referenced
- [ ] Historical value is assessed
- [ ] Removed from active indexes
- [ ] Tag updated to [ARCHIVED]

---

## Quality Metrics

### Target Metrics
- **Draft to Review Promotion:** 80% within 1 week
- **Review to Final Promotion:** 80% within 2 weeks
- **Active to Final Promotion:** When work completes
- **Final to Archived:** When no longer relevant
- **Overall Quality Score:** 8+ out of 10 for Final content

### Current Metrics
- **Draft Items:** 0
- **Review Items:** 0
- **Active Items:** 3 (Airbyte article, urllib3, engineering vault)
- **Final Items:** 14 (P1 migrated assets)
- **Archived Items:** 0

---

## Quality Issues

### Common Quality Issues
- **Incomplete Content:** Missing sections or information
- **Poor Organization:** Difficult to navigate or understand
- **Missing Attribution:** Source not credited
- **Outdated Information:** Content no longer accurate
- **Broken Links:** Internal or external links not working
- **Duplicate Content:** Same information in multiple locations

### Resolution Process
1. **Identify Issue** during review or quality check
2. **Assess Impact** - high, medium, or low priority
3. **Plan Resolution** - fix, update, or archive
4. **Execute Resolution** - make necessary changes
5. **Verify Resolution** - confirm issue is resolved

---

## Quality Tools

### Automated Quality Checks
- Link validation (future automation)
- Duplicate detection (future automation)
- Outdated content detection (future automation)
- Quality scoring (future automation)

### Manual Quality Checks
- Weekly review of new content
- Monthly comprehensive quality review
- Quarterly deep quality audit
- Annual complete quality assessment

---

## Best Practices

### Do's
- ✅ Use tags consistently
- ✅ Promote content through lifecycle stages
- ✅ Maintain high quality standards
- ✅ Document quality decisions
- ✅ Regular quality reviews

### Don'ts
- ❌ Don't skip quality stages
- ❌ Don't use inconsistent tagging
- ❌ Don't compromise on quality for speed
- ❌ Don't archive without documentation
- ❌ Don't ignore quality issues

---

**Guide Last Updated:** August 14, 2026
**Quality Status:** 🟢 Standards Defined
**Next Quality Review:** September 7, 2026
