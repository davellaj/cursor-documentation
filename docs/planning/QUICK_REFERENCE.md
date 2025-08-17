# Quick Reference: React Native + Next.js Project

## 🚀 Project Status

**Current Phase**: Phase 1 - Separate Repositories  
**Target Phase**: Phase 2 - Monorepo Architecture  
**Timeline**: 8 weeks to MVP completion

## 📱 React Native App

### Repository

- **Location**: [Repository URL]
- **Status**: Setup phase
- **Tech Stack**: React Native, React Navigation v6, [State Management]

### Key Commands

```bash
# Development
npx react-native start
npx react-native run-ios
npx react-native run-android

# Testing
npm test
npm run test:watch

# Build
npx react-native run-ios --configuration Release
npx react-native run-android --variant=release
```

## 🌐 Next.js Web App

### Repository

- **Location**: [Repository URL]
- **Status**: Setup phase
- **Tech Stack**: Next.js 14+, App Router, [Styling Solution]

### Key Commands

```bash
# Development
npm run dev
npm run build
npm run start

# Testing
npm test
npm run test:watch

# Linting
npm run lint
npm run lint:fix
```

## 🔄 Shared Code Strategy

### Current Approach

- **Design Tokens**: Manual copying between repos
- **Types**: Shared TypeScript interfaces
- **Utilities**: Common utility functions
- **APIs**: Shared API schemas and contracts

### Future Approach

- **Monorepo**: Unified codebase with workspaces
- **Packages**: Shared packages for common code
- **Build Tools**: Turborepo, Nx, or Lerna

## 🎨 Design System

### Colors

```typescript
export const colors = {
  primary: "#3b82f6",
  secondary: "#64748b",
  success: "#10b981",
  warning: "#f59e0b",
  error: "#ef4444",
};
```

### Typography

```typescript
export const typography = {
  h1: { fontSize: "32px", fontWeight: "bold" },
  h2: { fontSize: "24px", fontWeight: "semibold" },
  body: { fontSize: "16px", fontWeight: "normal" },
};
```

### Spacing

```typescript
export const spacing = {
  xs: "4px",
  sm: "8px",
  md: "16px",
  lg: "24px",
  xl: "32px",
};
```

## ⏰ Time Management

### Daily Schedule Template

- **Morning Planning**: [X] minutes
- **Development Block 1**: [X] hours
- **Break**: [X] minutes
- **Development Block 2**: [X] hours
- **Break**: [X] minutes
- **Development Block 3**: [X] hours
- **End-of-Day Review**: [X] minutes

### Time Allocation Strategy

- **Primary Focus**: [X] hours (e.g., React Native)
- **Secondary Focus**: [X] hours (e.g., Next.js)
- **Shared Infrastructure**: [X] hours
- **Documentation & Planning**: [X] hours

## 📋 Common Tasks

### Adding New Features

1. **Plan**: Define requirements and API contracts
2. **Implement**: Add to both apps simultaneously
3. **Test**: Ensure consistency across platforms
4. **Document**: Update shared documentation

### Code Sharing

1. **Identify**: Find common code patterns
2. **Extract**: Create shared utilities/types
3. **Sync**: Copy to both repositories
4. **Maintain**: Keep both versions in sync

### Testing Strategy

1. **Unit Tests**: Individual components and functions
2. **Integration Tests**: API and data flow
3. **E2E Tests**: Complete user journeys
4. **Cross-Platform**: Ensure consistency

## 🔧 Development Workflow

### Daily Routine

1. **Sync**: Pull latest changes from both repos
2. **Plan**: Review daily goals and tasks
3. **Develop**: Work on features in both apps
4. **Test**: Verify functionality across platforms
5. **Commit**: Push changes with clear messages

### Weekly Review

1. **Progress**: Update progress tracker
2. **Challenges**: Document issues and solutions
3. **Planning**: Plan next week's goals
4. **Reflection**: Review lessons learned

## 📚 Key Documents

- **[PROJECT_PLANNING.md](./PROJECT_PLANNING.md)**: Overall project strategy and architecture
- **[PROJECT_PROGRESS.md](./PROJECT_PROGRESS.md)**: Weekly progress tracking and updates
- **[BEST_PRACTICES.md](./BEST_PRACTICES.md)**: Development best practices and guidelines
- **[AI_FEATURES.md](./AI_FEATURES.md)**: Using AI to accelerate development

## 🎯 Current Sprint Goals

### Week [X] Objectives

- [ ] [Specific goal 1]
- [ ] [Specific goal 2]
- [ ] [Specific goal 3]

### Success Criteria

- [ ] [Measurable outcome 1]
- [ ] [Measurable outcome 2]
- [ ] [Measurable outcome 3]

## 🚧 Known Issues

### Technical Debt

- [ ] [Issue description] - [Priority]
- [ ] [Issue description] - [Priority]

### Blockers

- [ ] [Blocker description] - [Owner]
- [ ] [Blocker description] - [Owner]

## 🔗 Useful Links

### Documentation

- [React Native Docs](https://reactnative.dev/)
- [Next.js Docs](https://nextjs.org/docs)
- [TypeScript Docs](https://www.typescriptlang.org/)

### Tools

- [Expo](https://expo.dev/) - React Native development platform
- [Vercel](https://vercel.com/) - Next.js deployment
- [Storybook](https://storybook.js.org/) - Component development

### Community

- [React Native Community](https://github.com/react-native-community)
- [Next.js Community](https://github.com/vercel/next.js)
- [Discord Servers](https://discord.gg/) - Development communities

---

_This quick reference should be updated regularly as the project evolves. Keep it handy for daily development tasks and team communication._
