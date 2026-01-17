# Quickstart: High Score System

**Feature**: 001-high-score
**Date**: 2025-01-17

## Prerequisites

- Node.js 18+
- npm 9+
- Existing Tetris React project cloned and dependencies installed

## Quick Verification Steps

After implementing the High Score System, verify it works:

### 1. Start the Development Server

```bash
npm run dev
```

Open http://localhost:5173 in your browser.

### 2. Verify Leaderboard Button

- [ ] Leaderboard button visible on game screen
- [ ] Clicking button opens empty leaderboard (first run)
- [ ] Escape key or X button closes leaderboard

### 3. Verify Score Saving

1. Play a game until game over
2. Since leaderboard is empty, any score qualifies
3. Verify:
   - [ ] Name entry modal appears
   - [ ] Shows your score and level
   - [ ] Shows position (#1 for first score)
   - [ ] Input is auto-focused
   - [ ] Can type name (max 15 chars)
   - [ ] Enter key saves score
   - [ ] Score appears in leaderboard

### 4. Verify Persistence

1. Close the browser tab
2. Reopen http://localhost:5173
3. Open leaderboard
4. Verify:
   - [ ] Previous score is still there
   - [ ] Name, score, level, rank are correct

### 5. Verify Score Qualification

1. Play until you have 10 scores saved
2. Play a game and get a very low score
3. Verify:
   - [ ] No name entry modal appears (score didn't qualify)
   - [ ] Game over screen shows normally

4. Play a game and beat the #10 score
5. Verify:
   - [ ] Name entry modal appears
   - [ ] Shows correct position
   - [ ] After saving, lowest score is removed

### 6. Verify Clear Functionality

1. Open leaderboard
2. Click "Clear Scores" button
3. Verify:
   - [ ] Confirmation dialog appears
   - [ ] Cancel keeps scores intact
   - [ ] Confirm removes all scores
   - [ ] Leaderboard shows empty state

### 7. Verify Edge Cases

- [ ] Empty name → saves as "AAA"
- [ ] Whitespace-only name → saves as "AAA"
- [ ] 15+ character name → truncated to 15
- [ ] Escape during name entry → saves as "AAA"

## Running Tests

```bash
# Run all tests
npm run test

# Run with coverage
npm run test:coverage

# Run specific test file
npm run test -- tests/unit/useLeaderboard.test.ts
```

## Troubleshooting

### Leaderboard not persisting

1. Check browser localStorage is enabled
2. Check for localStorage quota exceeded errors in console
3. Verify STORAGE_KEY is consistent: `tetris_leaderboard`

### Name entry modal not appearing

1. Verify score qualification logic
2. Check useLeaderboard hook is properly connected
3. Verify game over callback is triggering

### Scores appearing in wrong order

1. Verify sort logic: score DESC, timestamp ASC for ties
2. Check timestamp is using Date.now() in milliseconds

## File Locations

| File | Purpose |
|------|---------|
| `src/hooks/useLeaderboard.ts` | Core leaderboard logic |
| `src/services/storage.ts` | localStorage operations |
| `src/types/leaderboard.ts` | Type definitions |
| `src/components/Leaderboard.tsx` | Score display |
| `src/components/NameEntryModal.tsx` | Name capture |
| `tests/unit/useLeaderboard.test.ts` | Hook tests |
| `tests/unit/storage.test.ts` | Storage tests |
