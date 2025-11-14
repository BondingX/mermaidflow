# CLAUDE.md - AI Assistant Guide for MermaidFlow

## Project Overview

**MermaidFlow** is a project designed to transform ideas into Mermaid diagrams. The goal is to provide an intuitive way to convert textual descriptions, concepts, or structured data into visual Mermaid diagram formats.

### Project Status
This is a **greenfield project** - currently in the initial phase with minimal setup. The repository contains:
- README.md with project description
- LICENSE (Apache License 2.0)
- Basic git repository structure

### Project Goals
- Convert natural language descriptions into Mermaid diagrams
- Support multiple diagram types (flowcharts, sequence diagrams, class diagrams, etc.)
- Provide an easy-to-use interface for diagram generation
- Enable customization and styling options

## Repository Structure

Currently, the repository is in its initial state. As development progresses, the following structure is recommended:

```
mermaidflow/
├── src/                    # Source code
│   ├── core/              # Core logic for diagram generation
│   ├── parsers/           # Text/input parsers
│   ├── generators/        # Mermaid syntax generators
│   ├── types/             # TypeScript type definitions
│   └── utils/             # Utility functions
├── tests/                 # Test files
│   ├── unit/             # Unit tests
│   └── integration/      # Integration tests
├── examples/              # Example inputs and outputs
├── docs/                  # Documentation
├── dist/                  # Build output (gitignored)
├── node_modules/          # Dependencies (gitignored)
├── package.json           # Project dependencies and scripts
├── tsconfig.json          # TypeScript configuration
├── .gitignore            # Git ignore rules
├── README.md             # Project README
├── LICENSE               # Apache License 2.0
└── CLAUDE.md             # This file
```

## Development Guidelines

### Technology Stack (Recommended)

Since no tech stack has been chosen yet, here are recommendations based on the project's nature:

**Language & Runtime:**
- **TypeScript** - For type safety and better developer experience
- **Node.js** - For runtime environment

**Core Dependencies:**
- A parser library (e.g., `unified`, `marked`, or custom parser)
- Mermaid syntax validation library
- CLI framework (e.g., `commander` or `yargs`) if building a CLI tool
- Testing framework (e.g., `Jest` or `Vitest`)

**Optional Dependencies:**
- LLM integration (OpenAI API, Anthropic API) for AI-powered parsing
- Web framework (e.g., `Express`, `Fastify`) if building an API
- Frontend framework (e.g., `React`, `Vue`, `Svelte`) if building a UI

### Code Conventions

#### Naming Conventions
- **Files**: Use kebab-case for filenames (e.g., `diagram-generator.ts`)
- **Classes**: Use PascalCase (e.g., `DiagramGenerator`)
- **Functions/Variables**: Use camelCase (e.g., `generateFlowchart`)
- **Constants**: Use UPPER_SNAKE_CASE (e.g., `MAX_DIAGRAM_SIZE`)
- **Interfaces/Types**: Use PascalCase with descriptive names (e.g., `DiagramConfig`, `ParseResult`)

#### Code Style
- Use 2 spaces for indentation
- Use semicolons
- Use single quotes for strings (unless template literals are needed)
- Maximum line length: 100 characters
- Always use TypeScript strict mode
- Prefer `const` over `let`, avoid `var`
- Use arrow functions for callbacks
- Use async/await over promises when possible

#### Comments
- Use JSDoc comments for public APIs
- Explain "why" not "what" in inline comments
- Keep comments up-to-date with code changes
- Use TODO comments for future improvements: `// TODO: Add support for custom themes`

### Diagram Types to Support

MermaidFlow should aim to support all major Mermaid diagram types:

1. **Flowchart** - Process flows and decision trees
2. **Sequence Diagram** - Interactions between entities over time
3. **Class Diagram** - Object-oriented class structures
4. **State Diagram** - State machines and transitions
5. **Entity Relationship Diagram** - Database schemas
6. **Gantt Chart** - Project timelines
7. **Pie Chart** - Data visualizations
8. **Git Graph** - Version control flows
9. **User Journey** - User experience flows
10. **Mindmap** - Hierarchical information

### Input Processing Strategy

When implementing input processing:

1. **Parse Input**: Accept various input formats (natural language, JSON, structured text)
2. **Extract Entities**: Identify key entities, relationships, and attributes
3. **Determine Diagram Type**: Auto-detect or allow explicit specification
4. **Generate Syntax**: Create valid Mermaid syntax
5. **Validate**: Ensure generated syntax is valid Mermaid code
6. **Return Result**: Provide the diagram code and optional metadata

### Error Handling

- Use custom error classes for different error types
- Provide helpful error messages with context
- Never expose internal implementation details in errors
- Log errors appropriately for debugging
- Gracefully handle invalid inputs

Example:
```typescript
class DiagramGenerationError extends Error {
  constructor(message: string, public input: string, public cause?: Error) {
    super(message);
    this.name = 'DiagramGenerationError';
  }
}
```

### Testing Strategy

- **Unit Tests**: Test individual functions and classes in isolation
- **Integration Tests**: Test the full pipeline from input to output
- **Snapshot Tests**: Verify generated Mermaid syntax matches expected output
- **Edge Cases**: Test with malformed inputs, empty inputs, very large inputs
- **Coverage Goal**: Aim for at least 80% code coverage

### Git Workflow

#### Branch Naming
- Feature branches: `feature/description` or `claude/claude-md-*` (for AI-generated branches)
- Bug fixes: `fix/description`
- Documentation: `docs/description`
- Refactoring: `refactor/description`

#### Commit Messages
Follow conventional commits format:
```
type(scope): brief description

Optional longer description

Optional footer
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

Examples:
- `feat(parser): add support for sequence diagrams`
- `fix(generator): handle edge case in flowchart generation`
- `docs(readme): update installation instructions`

#### Pull Request Process
1. Create feature branch from main
2. Implement changes with tests
3. Ensure all tests pass
4. Update documentation if needed
5. Create PR with clear description
6. Address review comments
7. Squash and merge when approved

### Dependencies Management

- Keep dependencies minimal and well-vetted
- Regularly update dependencies for security
- Use exact versions in package.json for stability
- Document why each dependency is needed
- Prefer native Node.js APIs when possible

### Security Considerations

- Validate and sanitize all user inputs
- Avoid code injection vulnerabilities
- Don't expose sensitive information in errors
- Use secure dependencies without known vulnerabilities
- Implement rate limiting if building an API
- Follow principle of least privilege

### Performance Considerations

- Optimize for common use cases
- Cache parsed results when appropriate
- Stream large outputs instead of loading in memory
- Set reasonable limits on input size
- Profile and optimize bottlenecks

### Documentation Requirements

When adding new features:

1. **Update README.md**: Add usage examples
2. **Add JSDoc comments**: Document public APIs
3. **Create examples**: Add to `examples/` directory
4. **Update CLAUDE.md**: Document architectural decisions
5. **Write tests**: Include test cases with documentation

### AI Assistant-Specific Guidelines

When working on this project as an AI assistant:

#### Before Starting Implementation
1. Check if package.json exists; if not, ask about preferred tech stack
2. Verify the current state of the repository
3. Understand the feature request in context of the project goals
4. Plan the implementation with clear steps

#### During Implementation
1. Follow the established code conventions
2. Write tests alongside implementation
3. Keep changes focused and atomic
4. Update documentation as you go
5. Validate generated Mermaid syntax

#### Code Quality Checks
- Ensure TypeScript compiles without errors
- Run linter and formatter if configured
- Verify all tests pass
- Check for security vulnerabilities
- Validate Mermaid diagram output

#### When Adding Dependencies
- Explain why the dependency is needed
- Check for lighter alternatives
- Verify the package is actively maintained
- Check license compatibility (Apache 2.0 compatible)
- Add to appropriate section (dependencies vs devDependencies)

#### Pull Request Preparation
- Write clear commit messages
- Include tests for new functionality
- Update relevant documentation
- Add examples if introducing new features
- Summarize changes in PR description

### Common Pitfalls to Avoid

1. **Invalid Mermaid Syntax**: Always validate generated diagrams
2. **Unhandled Edge Cases**: Consider empty inputs, very large inputs, special characters
3. **Poor Error Messages**: Provide context and suggestions for fixing
4. **Hardcoded Values**: Use configuration and constants
5. **Tight Coupling**: Keep parsers, generators, and validators separate
6. **Missing Tests**: Write tests for all new functionality
7. **Inconsistent Styling**: Follow established patterns

### Future Considerations

As the project grows, consider:

- **Plugin System**: Allow custom diagram types and parsers
- **Configuration File**: Support `.mermaidflowrc` for project-specific settings
- **CI/CD Pipeline**: Automate testing and deployment
- **Web Interface**: Build a web app for easier diagram generation
- **API Service**: Provide REST/GraphQL API for integration
- **CLI Tool**: Command-line interface for terminal users
- **VS Code Extension**: Editor integration for real-time preview
- **Template System**: Pre-built templates for common diagram types
- **Collaborative Features**: Share and collaborate on diagrams
- **Export Options**: Support multiple output formats (PNG, SVG, PDF)

## Quick Start for AI Assistants

When asked to work on this project:

1. **Read this file first** to understand the context
2. **Check current repository state** to see what exists
3. **Ask clarifying questions** if requirements are unclear
4. **Plan implementation** before writing code
5. **Follow conventions** established in this document
6. **Write tests** for new functionality
7. **Update documentation** as needed
8. **Commit and push** to the designated branch

## Resources

- [Mermaid Documentation](https://mermaid.js.org/)
- [Mermaid Syntax Reference](https://mermaid.js.org/intro/syntax-reference.html)
- [Mermaid Live Editor](https://mermaid.live/) - For testing generated diagrams
- [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)

## Questions or Clarifications

If anything is unclear or you need to make architectural decisions:

1. Reference this document for established patterns
2. Look for similar patterns in existing code
3. Ask the user for clarification if needed
4. Document the decision in code comments or this file

---

**Last Updated**: 2025-11-14
**Status**: Initial setup - project is in greenfield state
**Maintainers**: Check git commit history for contributors
