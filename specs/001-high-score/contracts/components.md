# Component Contracts: High Score System

**Feature**: 001-high-score
**Type**: React Components
**Date**: 2025-01-17

---

## Leaderboard

**Location**: `src/components/Leaderboard.tsx`

### Props Interface

```typescript
interface LeaderboardProps {
  entries: readonly ScoreEntry[];
  onClose: () => void;
  onClear?: () => void;
  highlightScore?: number; // Optional: highlight a specific score
}
```

### Behavior

- Displays ranked list of scores (1-10)
- Shows empty state when no entries
- Highlights the player's just-achieved score if provided
- Close button triggers onClose callback
- Clear button (if onClear provided) triggers confirmation then callback

### Accessibility

- Keyboard: Escape closes, Tab navigates buttons
- Screen reader: Table with proper headers and row labels
- Focus management: Focus trap within modal

### Visual Layout

```
┌────────────────────────────────┐
│        HIGH SCORES             │
│                          [X]   │
├────────────────────────────────┤
│ #  NAME         SCORE    LVL   │
├────────────────────────────────┤
│ 1  ACE          15000    8     │
│ 2  BOB          12500    7     │
│ 3  CAT          10000    6     │
│ ...                            │
├────────────────────────────────┤
│ [CLEAR SCORES]                 │
└────────────────────────────────┘
```

---

## NameEntryModal

**Location**: `src/components/NameEntryModal.tsx`

### Props Interface

```typescript
interface NameEntryModalProps {
  score: number;
  level: number;
  position: number; // 1-10, position achieved
  onSubmit: (name: string) => void;
  onCancel: () => void;
}
```

### Behavior

- Shows final score, level, and position achieved
- Input field for name entry (max 15 chars)
- Auto-focuses input on mount
- Enter key submits
- Escape key cancels (uses default name)
- Trims whitespace from input

### Accessibility

- Auto-focus on input
- Label associated with input
- Escape key dismisses
- Clear submit/cancel buttons

### Visual Layout

```
┌────────────────────────────────┐
│        NEW HIGH SCORE!         │
│                                │
│    You achieved #3 place!      │
│                                │
│    Score: 10,000               │
│    Level: 6                    │
│                                │
│    Enter your name:            │
│    ┌──────────────────────┐    │
│    │ AAA                  │    │
│    └──────────────────────┘    │
│                                │
│    [CANCEL]        [SAVE]      │
└────────────────────────────────┘
```

---

## LeaderboardButton

**Location**: `src/components/LeaderboardButton.tsx`

### Props Interface

```typescript
interface LeaderboardButtonProps {
  onClick: () => void;
  hasNewHighScore?: boolean; // Show indicator badge
}
```

### Behavior

- Button to open leaderboard from game screen
- Optional badge indicator for new high score
- Keyboard accessible (focusable, activates on Enter/Space)

### Visual Layout

```
┌─────────────────┐
│ 🏆 HIGH SCORES  │
└─────────────────┘

With badge:
┌─────────────────┐
│ 🏆 HIGH SCORES ●│  ← New score indicator
└─────────────────┘
```

---

## ConfirmDialog

**Location**: `src/components/ConfirmDialog.tsx`

### Props Interface

```typescript
interface ConfirmDialogProps {
  title: string;
  message: string;
  confirmLabel?: string; // Default: "Confirm"
  cancelLabel?: string;  // Default: "Cancel"
  onConfirm: () => void;
  onCancel: () => void;
  isDangerous?: boolean; // Style confirm button as destructive
}
```

### Behavior

- Generic confirmation dialog
- Used for clear leaderboard confirmation
- Enter confirms, Escape cancels
- Focus trap within dialog

### Visual Layout

```
┌────────────────────────────────┐
│        Clear Scores?           │
│                                │
│  This will delete all high     │
│  scores. This cannot be        │
│  undone.                       │
│                                │
│    [Cancel]    [Clear All]     │
└────────────────────────────────┘
```

---

## Integration with Game.tsx

The existing Game component will be modified to:

1. Add `<LeaderboardButton>` to the game UI
2. Show `<NameEntryModal>` on game over if score qualifies
3. Show `<Leaderboard>` when button clicked or after score saved
4. Use `useLeaderboard` hook for all leaderboard operations

### Modified Game State

```typescript
// Additional local state in Game component
const [showLeaderboard, setShowLeaderboard] = useState(false);
const [showNameEntry, setShowNameEntry] = useState(false);
const [pendingScore, setPendingScore] = useState<{score: number, level: number} | null>(null);
```
