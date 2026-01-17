<!--
================================================================================
SYNC IMPACT REPORT
================================================================================
Version Change: N/A → 1.0.0 (Initial ratification)
Modified Principles: N/A (Initial creation)
Added Sections:
  - Core Principles (7 principles)
  - Tech Stack Standards
  - Development Workflow
  - Quality Gates
  - Governance
Removed Sections: N/A
Templates Requiring Updates:
  - .specify/templates/plan-template.md: ✅ Compatible (Constitution Check section exists)
  - .specify/templates/spec-template.md: ✅ Compatible (User stories align with Game-First)
  - .specify/templates/tasks-template.md: ✅ Compatible (Test-first workflow supported)
Follow-up TODOs: None
================================================================================
-->

# Tetris React Constitution

## Core Principles

### I. Game-First Quality

All development decisions MUST prioritize the player experience. Features, fixes, and refactors
are evaluated by their impact on gameplay smoothness, responsiveness, and enjoyment.

**Non-negotiables**:
- Gameplay MUST feel responsive with no perceptible input lag
- Visual feedback MUST be immediate and clear
- Game state MUST be consistent and predictable
- Bugs affecting gameplay are P0 priority

**Rationale**: A game that isn't fun to play has failed its core purpose regardless of code quality.

### II. Test-Driven Development

Tests MUST be written before implementation. The Red-Green-Refactor cycle is mandatory for all
game logic and critical UI interactions.

**Non-negotiables**:
- Write failing test first, then implement to pass
- Game logic (scoring, collision, rotation) MUST have unit tests
- User interactions MUST have integration tests
- No PR merges with failing tests

**Rationale**: Game logic is complex with many edge cases; tests prevent regressions that ruin
player experience.

### III. Performance-Critical Rendering

The game MUST maintain 60fps rendering under all conditions. Performance is not optional.

**Non-negotiables**:
- Animation frames MUST complete within 16ms budget
- Input handling MUST not block render loop
- Memory allocations during gameplay MUST be minimized
- React re-renders MUST be optimized (memoization, stable references)

**Rationale**: Frame drops and stutters directly harm gameplay and player enjoyment.

### IV. Accessibility & Inclusive Design

The game MUST be playable by users with diverse abilities and preferences.

**Non-negotiables**:
- Keyboard controls MUST be the primary input method
- Sound MUST have mute/volume controls
- Visual design MUST have sufficient contrast
- Game state MUST be communicated through multiple channels (visual + audio)

**Rationale**: Accessibility expands the player base and improves UX for everyone.

### V. Component Modularity

UI components MUST be self-contained, reusable, and independently testable.

**Non-negotiables**:
- Components MUST have single responsibility
- Game logic MUST be separated from presentation (hooks pattern)
- Styling MUST be scoped (CSS Modules)
- Component dependencies MUST be explicit via props

**Rationale**: Modularity enables testing, maintenance, and future enhancements.

### VI. Type Safety

TypeScript MUST be used with strict configuration. Runtime type errors are unacceptable.

**Non-negotiables**:
- `strict: true` in tsconfig.json
- No `any` types without explicit justification
- Game state types MUST be exhaustively defined
- Props interfaces MUST be explicit

**Rationale**: Type safety catches bugs at compile time before they affect players.

### VII. Simplicity & YAGNI

Start simple. Add complexity only when proven necessary by actual requirements.

**Non-negotiables**:
- No premature abstractions
- No features without clear user value
- Prefer readable code over clever code
- Delete unused code immediately

**Rationale**: Complexity is the enemy of maintainability and velocity.

## Tech Stack Standards

**Runtime**: React 18+ with functional components and hooks
**Language**: TypeScript 5+ with strict mode enabled
**Build**: Vite for development and production builds
**Styling**: CSS Modules for scoped, maintainable styles
**Audio**: Web Audio API for low-latency sound synthesis
**Testing**: Vitest for unit/integration tests

**Constraints**:
- No external audio files; synthesize all sounds
- No state management libraries; React state + hooks suffice
- No CSS-in-JS libraries; CSS Modules only
- Browser support: Modern evergreen browsers only

## Development Workflow

**Branch Strategy**:
- `main` branch is always deployable
- Feature branches: `feature/[description]`
- Bug fixes: `fix/[description]`
- All changes via pull request

**Code Review Requirements**:
- All PRs require at least one approval
- Tests MUST pass before merge
- Constitution compliance MUST be verified

**Commit Standards**:
- Conventional commits format: `type(scope): description`
- Types: feat, fix, refactor, test, docs, chore
- Commits SHOULD be atomic and focused

## Quality Gates

**Before PR Creation**:
- [ ] All tests pass locally
- [ ] No TypeScript errors
- [ ] Linting passes with no warnings
- [ ] Game runs without console errors

**Before Merge**:
- [ ] CI pipeline passes
- [ ] Code review approved
- [ ] No performance regressions (60fps maintained)
- [ ] Accessibility not degraded

**Test Coverage Expectations**:
- Game logic: 90%+ coverage
- Hooks: 80%+ coverage
- Components: Critical paths covered

## Governance

This constitution supersedes all other development practices for this project. When in conflict,
constitution principles take precedence.

**Amendment Process**:
1. Propose change via PR to constitution.md
2. Document rationale and impact analysis
3. Update version per semantic versioning:
   - MAJOR: Principle removal or incompatible redefinition
   - MINOR: New principle or significant expansion
   - PATCH: Clarifications and wording improvements
4. Update dependent templates if affected

**Compliance**:
- All PRs MUST verify constitution compliance
- Violations require explicit justification in Complexity Tracking
- Regular review during retrospectives

**Version**: 1.0.0 | **Ratified**: 2025-01-17 | **Last Amended**: 2025-01-17
