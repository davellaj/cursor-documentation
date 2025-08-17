# Project Instance Template

## 📋 How to Use This Template

This document shows you how to create project-specific instances of the planning templates in your individual repositories.

## 🚀 Setup Instructions

### 1. Copy Templates to Your Repos

```bash
# In your React Native repo
mkdir docs
cp /path/to/cursor/docs/planning/PROJECT_PLANNING.md docs/
cp /path/to/cursor/docs/planning/PROJECT_PROGRESS.md docs/
cp /path/to/cursor/docs/planning/QUICK_REFERENCE.md docs/

# In your Next.js repo
mkdir docs
cp /path/to/cursor/docs/planning/PROJECT_PLANNING.md docs/
cp /path/to/cursor/docs/planning/PROJECT_PROGRESS.md docs/
cp /path/to/cursor/docs/planning/QUICK_REFERENCE.md docs/
```

### 2. Customize for Your Project

#### Update PROJECT_PLANNING.md

- Replace `[Project Name]` with your actual project name
- Update tech stack decisions
- Modify timelines and milestones
- Add your specific architecture plans

#### Update PROJECT_PROGRESS.md

- Set actual start dates
- Update team member names
- Modify task lists for your specific features
- Add your project's specific challenges

#### Update QUICK_REFERENCE.md

- Add your actual repository URLs
- Update with your chosen tech stack
- Include your specific commands and workflows
- Add your project's design tokens

## 🔄 Daily Workflow

### Morning (5 minutes)

1. **Open PROJECT_PROGRESS.md** in your current repo
2. **Review yesterday's progress**
3. **Set today's goals**
4. **Check for blockers**

### During Development

1. **Reference QUICK_REFERENCE.md** for commands
2. **Update progress** as you complete tasks
3. **Document decisions** and challenges
4. **Note lessons learned**

### End of Day (5 minutes)

1. **Update completed tasks**
2. **Note any blockers**
3. **Plan tomorrow's priorities**
4. **Commit documentation changes**

## 📊 Weekly Sync Process

### Sunday Evening (30 minutes)

1. **Review week's progress** in both repos
2. **Update milestone status**
3. **Identify patterns** and lessons learned
4. **Plan next week's goals**

### Monthly Review (1 hour)

1. **Assess overall progress**
2. **Update architecture decisions**
3. **Revise timelines** if needed
4. **Sync back to template repo** with improvements

## 🎯 Example Customization

### Before (Template)

```markdown
## 🎯 Project Overview

This document tracks the development of a [Project Type] that will eventually evolve from separate repositories into a shared monorepo architecture.

### Project Goals

- **App 1**: [Description]
- **App 2**: [Description]
- **Shared Codebase**: [Description]
```

### After (Your Project)

```markdown
## 🎯 Project Overview

This document tracks the development of a cross-platform task management application that will eventually evolve from separate repositories into a shared monorepo architecture.

### Project Goals

- **React Native App**: Mobile task management for iOS and Android
- **Next.js Web App**: Web-based task management with team collaboration
- **Shared Codebase**: Common components, themes, and API logic
```

## 🔗 Cross-Repository References

### In Your Project Repos

```markdown
## 📚 Related Documentation

- **Cursor Usage**: [Link to this cursor repo]
- **Planning Templates**: [Link to planning folder]
- **Progress Tracking**: [Link to progress template]
```

### In This Template Repo

```markdown
## 📚 Project Examples

- **React Native + Next.js**: [Link to your project]
- **Monorepo Migration**: [Link to your migration plan]
- **Cross-Platform Strategy**: [Link to your implementation]
```

## 📝 Best Practices

### Keep Templates Generic

- Use placeholders like `[Project Name]`, `[Tech Stack]`
- Include examples but mark them clearly
- Focus on structure and process, not specific details

### Keep Instances Specific

- Include actual project names and details
- Use real dates and timelines
- Document actual decisions and challenges
- Include project-specific code examples

### Regular Sync

- Update templates monthly with lessons learned
- Share successful patterns with the community
- Keep templates current with best practices
- Document common pitfalls and solutions

## 🚀 Getting Started Checklist

- [ ] Copy templates to both project repos
- [ ] Customize with your project details
- [ ] Set up daily workflow
- [ ] Establish weekly sync process
- [ ] Create cross-repository links
- [ ] Start tracking progress
- [ ] Document first week's lessons

---

_This template helps you maintain the balance between reusable planning tools and project-specific documentation. The key is regular updates and cross-repository synchronization._
