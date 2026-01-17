# Tasks: High Score System

**Input**: Design documents from `/specs/001-high-score/`
**Prerequisites**: plan.md, spec.md, data-model.md, contracts/

**Tests**: Included per Constitution Principle II (Test-Driven Development)

**Organization**: Tasks grouped by user story for independent implementation and testing.

## Format: `[ID] [P?] [Story?] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: US1, US2, US3 (maps to spec.md user stories)
- Exact file paths included in descriptions

## Path Conventions

- **Single project**: `src/`, `tests/` at repository root

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Testing framework and project structure

- [ ] T001 Install Vitest and React Testing Library dependencies via `npm install -D vitest @testing-library/react @testing-library/jest-dom jsdom`
- [ ] T002 Configure Vitest in vite.config.ts with jsdom environment and test globals
- [ ] T003 Create test setup file at tests/setup.ts with jest-dom matchers
- [ ] T004 [P] Add test script to package.json: `"test": "vitest"`
- [ ] T005 [P] Create tests/unit/ directory structure
- [ ] T006 [P] Create src/services/ directory structure

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core types, storage service, and hook that ALL user stories depend on

**CRITICAL**: No user story work can begin until this phase is complete

### Tests for Foundational

- [ ] T007 [P] Write unit tests for storage service in tests/unit/storage.test.ts (loadScores, saveScores, clearScores, validation)
- [ ] T008 [P] Write unit tests for useLeaderboard hook in tests/unit/useLeaderboard.test.ts (entries, qualifies, addEntry, clearAll)

### Implementation for Foundational

- [ ] T009 Create ScoreEntry and Leaderboard types in src/types/leaderboard.ts
- [ ] T010 Implement storage service with loadScores, saveScores, clearScores, isScoreEntry, validateScores in src/services/storage.ts
- [ ] T011 Implement useLeaderboard hook with entries, isLoading, qualifies, getPosition, addEntry, clearAll in src/hooks/useLeaderboard.ts
- [ ] T012 Run tests to verify foundational implementation passes in tests/unit/

**Checkpoint**: Foundation ready - storage persists, hook manages state, all tests pass

---

## Phase 3: User Story 1 - View High Scores (Priority: P1)

**Goal**: Players can view a ranked leaderboard of top 10 scores

**Independent Test**: Open leaderboard from game screen, see ranked entries with name/score/level, close leaderboard

### Tests for User Story 1

- [ ] T013 [P] [US1] Write component tests for Leaderboard in tests/unit/Leaderboard.test.tsx (renders entries, empty state, close button)
- [ ] T014 [P] [US1] Write component tests for LeaderboardButton in tests/unit/LeaderboardButton.test.tsx (click handler, badge indicator)

### Implementation for User Story 1

- [ ] T015 [P] [US1] Create Leaderboard.module.css with neon theme styling in src/components/Leaderboard.module.css
- [ ] T016 [P] [US1] Create LeaderboardButton.module.css with button styling in src/components/LeaderboardButton.module.css
- [ ] T017 [US1] Implement Leaderboard component with entries display, empty state, close button in src/components/Leaderboard.tsx
- [ ] T018 [US1] Implement LeaderboardButton component with onClick and badge indicator in src/components/LeaderboardButton.tsx
- [ ] T019 [US1] Integrate LeaderboardButton into Game.tsx with showLeaderboard state
- [ ] T020 [US1] Integrate Leaderboard modal into Game.tsx with useLeaderboard hook
- [ ] T021 [US1] Add keyboard support (Escape to close) for Leaderboard in src/components/Leaderboard.tsx
- [ ] T022 [US1] Run tests to verify US1 implementation passes

**Checkpoint**: User Story 1 complete - leaderboard viewable, empty state works, keyboard accessible

---

## Phase 4: User Story 2 - Save Score After Game Over (Priority: P1)

**Goal**: Players are prompted to enter name after qualifying score and score is saved

**Independent Test**: Play until game over, get prompted for name if score qualifies, enter name, see score in leaderboard

### Tests for User Story 2

- [ ] T023 [P] [US2] Write component tests for NameEntryModal in tests/unit/NameEntryModal.test.tsx (displays score/level/position, input validation, submit/cancel)

### Implementation for User Story 2

- [ ] T024 [US2] Create NameEntryModal.module.css with modal styling in src/components/NameEntryModal.module.css
- [ ] T025 [US2] Implement NameEntryModal component with score display, name input, submit/cancel buttons in src/components/NameEntryModal.tsx
- [ ] T026 [US2] Add auto-focus and keyboard handling (Enter/Escape) to NameEntryModal in src/components/NameEntryModal.tsx
- [ ] T027 [US2] Integrate NameEntryModal into Game.tsx with game over detection and qualifies() check
- [ ] T028 [US2] Connect NameEntryModal submit to addEntry() from useLeaderboard in src/components/Game.tsx
- [ ] T029 [US2] Add high score sound effect to soundManager in src/utils/sounds.ts
- [ ] T030 [US2] Run tests to verify US2 implementation passes

**Checkpoint**: User Story 2 complete - scores save on game over, name entry works, persistence verified

---

## Phase 5: User Story 3 - Clear Leaderboard (Priority: P3)

**Goal**: Players can reset the leaderboard with confirmation

**Independent Test**: Open leaderboard with scores, click clear, confirm, verify empty state

### Tests for User Story 3

- [ ] T031 [P] [US3] Write component tests for ConfirmDialog in tests/unit/ConfirmDialog.test.tsx (title/message, confirm/cancel callbacks, keyboard)

### Implementation for User Story 3

- [ ] T032 [US3] Create ConfirmDialog.module.css with dialog styling in src/components/ConfirmDialog.module.css
- [ ] T033 [US3] Implement ConfirmDialog component with title, message, confirm/cancel buttons in src/components/ConfirmDialog.tsx
- [ ] T034 [US3] Add keyboard handling (Enter/Escape) to ConfirmDialog in src/components/ConfirmDialog.tsx
- [ ] T035 [US3] Add clear button to Leaderboard component that triggers ConfirmDialog in src/components/Leaderboard.tsx
- [ ] T036 [US3] Connect ConfirmDialog confirm action to clearAll() from useLeaderboard in src/components/Leaderboard.tsx
- [ ] T037 [US3] Run tests to verify US3 implementation passes

**Checkpoint**: User Story 3 complete - clear with confirmation works, leaderboard resets

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Final validation and cleanup

- [ ] T038 Run full test suite and verify all tests pass via `npm run test`
- [ ] T039 Run TypeScript type check and fix any errors via `npm run build`
- [ ] T040 Run linting and fix any warnings via `npm run lint`
- [ ] T041 Validate quickstart.md scenarios manually (view, save, persist, clear)
- [ ] T042 Verify 60fps performance during leaderboard interactions
- [ ] T043 Test edge cases: empty name, long name, corrupted storage, tie scores

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup - BLOCKS all user stories
- **User Story 1 (Phase 3)**: Depends on Foundational
- **User Story 2 (Phase 4)**: Depends on Foundational (can parallel with US1)
- **User Story 3 (Phase 5)**: Depends on Foundational (can parallel with US1/US2)
- **Polish (Phase 6)**: Depends on all user stories complete

### User Story Dependencies

- **US1 (View)**: Independent after Foundational
- **US2 (Save)**: Independent after Foundational, but integration with Game.tsx may touch same file as US1
- **US3 (Clear)**: Depends on Leaderboard component from US1 existing

### Recommended Execution Order

For single developer: Phase 1 → Phase 2 → Phase 3 → Phase 4 → Phase 5 → Phase 6

### Parallel Opportunities

```bash
# Phase 1 parallel tasks:
T004, T005, T006

# Phase 2 parallel tests:
T007, T008

# Phase 3 parallel tasks:
T013, T014 (tests)
T015, T016 (styles)

# After Foundational, US1 and US2 can run in parallel if different developers
```

---

## Implementation Strategy

### MVP First (US1 + US2)

1. Complete Phase 1: Setup (Vitest configuration)
2. Complete Phase 2: Foundational (types, storage, hook)
3. Complete Phase 3: User Story 1 (view leaderboard)
4. Complete Phase 4: User Story 2 (save scores)
5. **STOP and VALIDATE**: Full gameplay loop works
6. Deploy MVP

### Incremental Delivery

1. Setup + Foundational → Core infrastructure ready
2. Add US1 → View leaderboard works → Demo
3. Add US2 → Save scores works → Demo (MVP!)
4. Add US3 → Clear works → Demo
5. Polish → Production ready

---

## Notes

- [P] tasks = different files, no dependencies
- Constitution requires TDD: write failing tests before implementation
- All components use CSS Modules (*.module.css)
- Keyboard accessibility required per Constitution Principle IV
- Commit after each task or logical group
- Run tests after each implementation task
