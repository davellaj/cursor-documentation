# Cursor Rules & Guidelines

## 🎯 Core Principles

### 1. AI as a Partner, Not a Replacement

- Use AI to enhance your productivity, not replace your thinking
- Always review and understand AI-generated code
- Don't blindly accept AI suggestions without verification

### 2. Code Quality First

- Prioritize readable, maintainable code over clever solutions
- Follow established coding standards and conventions
- Use AI to help with boilerplate, not complex logic decisions

### 3. Security & Privacy

- Never share sensitive information (API keys, passwords, etc.) with AI
- Be cautious with proprietary or confidential code
- Use environment variables for sensitive configuration

## 📝 Code Generation Rules

### ✅ What AI Should Help With

- Boilerplate code and repetitive patterns
- Documentation and comments
- Test case generation
- Code refactoring suggestions
- Bug identification and fixes
- Performance optimization hints

### ❌ What AI Should NOT Handle

- Business logic decisions
- Security-critical implementations
- Complex architectural decisions
- Proprietary algorithms
- User authentication flows

## 🔒 Security Guidelines

### API Keys & Secrets

```
❌ WRONG: "Here's my API key: sk-1234567890abcdef"
✅ RIGHT: "I need help with an API call using environment variables"
```

### Code Review

- Always review AI-generated code for security vulnerabilities
- Pay special attention to user input handling
- Verify authentication and authorization logic

## 📚 Documentation Standards

### AI Prompts

- Be specific and clear about your requirements
- Include context about your project and constraints
- Specify the programming language and framework
- Mention any specific coding standards you follow

### Example Good Prompt

```
"Help me create a React component for a user profile form.
Requirements: TypeScript, follows our team's ESLint rules,
includes form validation, and uses our design system components."
```

## 🚫 Anti-Patterns to Avoid

1. **Copy-Paste Without Understanding**: Always understand what AI generates
2. **Over-Reliance**: Don't use AI for every small task
3. **Ignoring Context**: AI doesn't know your full project context
4. **Blind Trust**: Always verify AI suggestions against best practices

## ✅ Best Practices

1. **Iterative Refinement**: Start with AI suggestions and refine them
2. **Context Preservation**: Keep relevant files open when asking for help
3. **Version Control**: Commit working code before major AI-assisted changes
4. **Testing**: Always test AI-generated code thoroughly
5. **Learning**: Use AI to learn new patterns and techniques

## 🔄 Workflow Guidelines

### Before Using AI

1. Understand the problem you're trying to solve
2. Gather relevant context and requirements
3. Check existing codebase for similar patterns

### During AI Interaction

1. Be specific about your needs
2. Ask for explanations when needed
3. Iterate on suggestions to improve them

### After AI Assistance

1. Review and understand the generated code
2. Test thoroughly
3. Refactor if needed for consistency
4. Document any new patterns learned

## 📋 Checklist for AI-Generated Code

- [ ] Code follows project conventions
- [ ] Security considerations addressed
- [ ] Error handling implemented
- [ ] Tests written (if applicable)
- [ ] Documentation updated
- [ ] Performance implications considered
- [ ] Accessibility requirements met
- [ ] Cross-browser compatibility verified

---

_Remember: AI is a powerful tool, but you are the developer. Use it wisely and always maintain control over your code quality and decisions._
