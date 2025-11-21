# GitHub Copilot Instructions

Optimised instruction system for GitHub Copilot that delivers expert-level engineering guidance across Python, Go, Docker, and documentation workflows.

## Features

- **Structured workflow framework** - 6-phase development loop with confidence-based execution
- **Multi-language support** - Comprehensive conventions for Python, Go, Docker, Airflow, and Markdown
- **Engineering excellence** - SOLID principles, test pyramid, and clean code practices
- **Template library** - Production-ready templates for PRDs, specifications, and documentation
- **Smart prompts** - Task-specific prompt templates for common development workflows

## Quick Start

1. **Copy instructions to your workspace**

   ```bash
   cp -r instructions/ ~/.config/github/instructions/
   ```

2. **Reference in your project**

   GitHub Copilot automatically loads instructions from `~/.config/github/instructions/`

3. **Start using**

   Copilot will apply language-specific conventions based on file types and provide workflow guidance

## Structure

```
instructions/
├── copilot-instructions.md          # Master configuration
├── core/                             # Shared engineering principles
│   ├── engineering-principles.instructions.md
│   ├── workflow-standards.instructions.md
│   └── tool-configurations.instructions.md
├── language/                         # Language-specific conventions
│   ├── python.instructions.md
│   ├── golang.instructions.md
│   ├── docker.instructions.md
│   ├── markdown.instructions.md
│   └── airflow.instructions.md
├── templates/                        # Documentation templates
│   ├── prd-templates.md
│   ├── specification-templates.md
│   └── commit-message-examples.md
└── quick-reference/
    └── instruction-index.md          # Decision framework

prompts/
├── workflow/                         # Development workflow prompts
│   ├── create-prd.prompt.md
│   ├── create-specification.prompt.md
│   ├── create-project-plan.prompt.md
│   └── create-test-strategy.prompt.md
├── content/                          # Content generation prompts
│   └── create-readme.prompt.md
└── analysis/
    └── technology-stack-blueprint.prompt.md
```

## Core Workflows

### Development Workflow (6-Phase Loop)

1. **Analyse** - Understand requirements using EARS notation
2. **Design** - Create technical architecture and error handling strategy
3. **Implement** - Write production-quality code following language conventions
4. **Validate** - Execute comprehensive tests with edge case coverage
5. **Reflect** - Refactor for maintainability and update documentation
6. **Handoff** - Prepare PR with changelog and transition plan

### Confidence-Based Execution

| Confidence | Approach            | When                                       |
| ---------- | ------------------- | ------------------------------------------ |
| >85%       | Full implementation | Clear requirements, familiar tech          |
| 66-85%     | PoC first           | Some unknowns, needs validation            |
| <66%       | Research first      | Many unknowns, unclear scope               |
| Any        | Minimal fix + debt  | Emergency fixes requiring quick turnaround |

## Language Support

### Python (3.11+)

- Modern type hints with built-in generics
- Google-style docstrings
- pytest with AAA pattern
- ruff for formatting and linting
- Target >80% test coverage

### Go (1.21+)

- Idiomatic Go with modern features (generics, slices package)
- Table-driven tests with subtests
- golangci-lint with comprehensive linters
- Accept interfaces, return structs
- Explicit error handling with wrapping

### Docker

- Multi-stage builds for optimised images
- Security-first approach (non-root users, pinned versions)
- Alpine/slim base images
- Layer caching optimisation

### Documentation

- GitHub Flavoured Markdown
- New Zealand English
- Sentence case headings
- Professional tone, minimal emoji usage

## Templates

### PRD Template

Generate comprehensive product requirements with:

- User stories in standard format
- EARS notation for requirements
- Success metrics and acceptance criteria
- Technical considerations

### Specification Template

Create technical specifications including:

- Architecture overview
- Error handling matrix
- Testing strategy
- Performance considerations

### Commit Messages

Follow conventional commit format:

```
<type>(<scope>): <emoji> <description>

<detailed explanation>
<breaking changes>
<issue references>
```

## Configuration

The system automatically applies instructions based on:

- **File patterns** - `**/*.py` → Python conventions, `**/*.go` → Go conventions
- **File location** - `**/dags/**/*.py` → Airflow conventions
- **Task type** - Development, review, documentation, testing

## Best Practices

### Code Quality

- Apply SOLID principles pragmatically
- Write self-documenting code
- Comment WHY, not WHAT
- Follow test pyramid (70% unit, 20% integration, 10% e2e)

### Testing

- Use AAA pattern (Arrange, Act, Assert)
- Write descriptive test names
- Test happy paths, edge cases, and error conditions
- Mock external dependencies appropriately

### Documentation

- Keep README concise and actionable
- Use templates for consistency
- Update documentation with code changes
- Include examples and usage patterns

## Prompts

### Workflow Prompts

- **create-prd.prompt.md** - Generate product requirements documents
- **create-specification.prompt.md** - Create technical specifications
- **create-project-plan.prompt.md** - Build GitHub project plans
- **create-test-strategy.prompt.md** - Design comprehensive test strategies

### Content Prompts

- **create-readme.prompt.md** - Generate professional README files
- **technology-stack-blueprint.prompt.md** - Analyse and document technology stacks

## Support

For detailed guidance on specific topics:

- **Engineering principles** - See `instructions/core/engineering-principles.instructions.md`
- **Workflow standards** - See `instructions/core/workflow-standards.instructions.md`
- **Language conventions** - See respective files in `instructions/language/`
- **Quick decisions** - See `instructions/quick-reference/instruction-index.md`

---

**Version**: 1.0  
**Last Updated**: 22 November 2025  
**Maintained by**: Rory
