# Example Workflow: React Native + Next.js Project

## 🎯 Real-World Usage Example

This document shows exactly how to use the planning templates during your actual project development.

## 📱 Day 1: Project Setup

### Morning (9:00 AM)

1. **Open PROJECT_PROGRESS.md** in your React Native repo
2. **Update Week 1 goals**:

   ```markdown
   ### 🎯 Goals for This Week

   - [x] Initialize React Native repository ✅
   - [ ] Initialize Next.js repository
   - [ ] Set up development environments
   - [ ] Define project structure and naming conventions
   ```

3. **Set today's priorities**:

   ```markdown
   ### 🔄 In Progress

   - [x] Setting up shared design tokens
   - [ ] Planning component architecture
   - [ ] Defining API contracts
   ```

### During Development (10:00 AM - 5:00 PM)

1. **Reference QUICK_REFERENCE.md** for commands:

   ```bash
   # React Native setup
   npx react-native init TaskManagerApp
   cd TaskManagerApp
   npm install @react-navigation/native
   ```

2. **Update progress** as you complete tasks:

   ```markdown
   ### ✅ Completed Tasks

   - [x] Repository created ✅
   - [x] Development environment configured ✅
   - [x] Basic project structure established ✅
   - [ ] Dependencies installed
   ```

3. **Document decisions**:

   ```markdown
   ### 📝 Notes & Decisions

   - **Tech Stack Decision**: Chose Zustand for state management (lighter than Redux)
   - **Architecture Decision**: Starting with separate repos, planning monorepo migration
   - **Design System**: Using NativeBase for cross-platform consistency
   ```

### End of Day (5:00 PM)

1. **Update time tracking**:

   ```markdown
   ### 📊 Time Tracking

   - **React Native Setup**: 6 hours
   - **Next.js Setup**: 0 hours
   - **Planning & Documentation**: 2 hours
   - **Total**: 8 hours
   ```

2. **Plan tomorrow**:

   ```markdown
   ### 🔄 In Progress

   - [ ] Setting up Next.js repository
   - [ ] Installing remaining React Native dependencies
   - [ ] Creating initial shared types
   ```

## 🌐 Day 2: Next.js Setup

### Morning (9:00 AM)

1. **Switch to Next.js repo**
2. **Copy progress from yesterday**:

   ```markdown
   ### ✅ Completed Tasks

   - [x] React Native repository created ✅
   - [x] React Native development environment configured ✅
   - [x] React Native basic project structure established ✅
   - [ ] Next.js repository created
   - [ ] Next.js development environment configured
   ```

### During Development

1. **Set up Next.js project**:

   ```bash
   npx create-next-app@latest task-manager-web --typescript --tailwind --app
   cd task-manager-web
   npm install zustand @headlessui/react
   ```

2. **Update progress**:

   ```markdown
   ### ✅ Completed Tasks

   - [x] Next.js repository created ✅
   - [x] Next.js development environment configured ✅
   - [x] Next.js basic project structure established ✅
   - [x] Dependencies installed ✅
   ```

## 🔄 Weekly Sync (Sunday Evening)

### Review Both Repos

1. **React Native Progress**:

   ```markdown
   ### Week 1 Summary

   - ✅ Repository setup complete
   - ✅ Development environment ready
   - 🔄 Basic navigation structure (80% complete)
   - ⏳ State management setup (planned for Week 2)
   ```

2. **Next.js Progress**:

   ```markdown
   ### Week 1 Summary

   - ✅ Repository setup complete
   - ✅ Development environment ready
   - 🔄 Routing structure (60% complete)
   - ⏳ Component library setup (planned for Week 2)
   ```

### Update Shared Planning

1. **Cross-reference progress**:

   ```markdown
   ### Shared Infrastructure Progress

   - **Design Tokens**: 90% defined, ready for implementation
   - **Type Definitions**: 70% planned, need to start implementation
   - **API Structure**: 50% planned, need more detail
   ```

2. **Plan Week 2**:

   ```markdown
   ### Week 2 Priorities

   - **React Native**: Complete navigation, start state management
   - **Next.js**: Complete routing, start component library
   - **Shared**: Implement design tokens, start type definitions
   ```

## 📊 Monthly Review (End of Month 1)

### Assess Progress

1. **Timeline Check**:

   ```markdown
   ### Month 1 Assessment

   - **Week 1**: ✅ On track (setup complete)
   - **Week 2**: ✅ On track (navigation/routing complete)
   - **Week 3**: 🔄 Slightly behind (core features 70% complete)
   - **Week 4**: ⏳ Need to accelerate (API integration 40% complete)
   ```

2. **Architecture Decisions**:

   ```markdown
   ### Key Decisions Made

   - **State Management**: Zustand chosen for both apps
   - **UI Library**: NativeBase for mobile, Headless UI for web
   - **Styling**: React Native StyleSheet + Tailwind CSS
   - **Testing**: Jest + React Testing Library for both
   ```

### Update Templates

1. **Sync back to cursor repo**:

   ```markdown
   ### Lessons Learned

   - **Separate repos**: Good for initial development, challenging for coordination
   - **Shared types**: Need to implement earlier to avoid duplication
   - **Design tokens**: Should be implemented before component development
   - **Testing setup**: Do this early to avoid technical debt
   ```

## 🚀 Monorepo Planning (Month 2)

### Assess Readiness

1. **Prerequisites Check**:

   ```markdown
   ### Monorepo Readiness

   - [x] Both apps are stable and functional ✅
   - [x] Shared code is well-defined and tested ✅
   - [ ] Team is familiar with monorepo concepts 🔄
   - [ ] Build and deployment pipelines are documented ⏳
   ```

2. **Migration Planning**:

   ```markdown
   ### Migration Strategy

   - **Week 1**: Set up monorepo structure with Turborepo
   - **Week 2**: Migrate React Native app to apps/mobile
   - **Week 3**: Migrate Next.js app to apps/web
   - **Week 4**: Extract shared packages and test build
   ```

## 📝 Daily Template Usage

### PROJECT_PROGRESS.md

- **Update every day** with actual progress
- **Use real dates** and time estimates
- **Document actual challenges** and solutions
- **Track real decisions** and their reasoning

### QUICK_REFERENCE.md

- **Keep commands current** with your actual setup
- **Update URLs** to your actual repositories
- **Add project-specific** workflows and shortcuts
- **Include actual** design tokens and configurations

### PROJECT_PLANNING.md

- **Update weekly** with architectural decisions
- **Revise timelines** based on actual progress
- **Document challenges** and solutions found
- **Plan next phases** based on current status

## 🔗 Cross-Repository Coordination

### In React Native Repo

```markdown
## 📚 Related Documentation

- **Cursor Usage**: [Link to cursor repo]
- **Web App Progress**: [Link to Next.js repo docs]
- **Shared Planning**: [Link to shared planning doc]
```

### In Next.js Repo

```markdown
## 📚 Related Documentation

- **Cursor Usage**: [Link to cursor repo]
- **Mobile App Progress**: [Link to React Native repo docs]
- **Shared Planning**: [Link to shared planning doc]
```

### In Cursor Repo

```markdown
## 📚 Project Examples

- **React Native + Next.js**: [Link to your project]
- **Monorepo Migration**: [Link to your migration plan]
- **Cross-Platform Strategy**: [Link to your implementation]
```

---

_This workflow shows how to maintain the balance between template maintenance and project-specific documentation. The key is regular updates and cross-repository synchronization._
