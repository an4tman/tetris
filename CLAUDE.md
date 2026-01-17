# Tetris React Development Guidelines

Auto-generated from all feature plans. Last updated: 2025-01-17

## Active Technologies

- **Language**: TypeScript 5.6+ with strict mode
- **Framework**: React 18.3
- **Build**: Vite 6.0
- **Testing**: Vitest (to be configured)
- **Storage**: Browser localStorage (JSON serialization)
- **Styling**: CSS Modules

## Project Structure

```text
src/
├── components/          # React components
│   └── Game.tsx         # Main game component
├── hooks/               # Custom React hooks
│   └── useGameLogic.ts  # Core game state management
├── services/            # Service modules
├── types/               # TypeScript type definitions
│   └── game.ts          # Game state types
└── utils/               # Utility functions
    ├── sounds.ts        # Web Audio API sound synthesis
    └── tetrominos.ts    # Tetromino definitions

tests/                   # Test directory (to be created)
├── unit/                # Unit tests
└── integration/         # Integration tests
```

## Commands

```bash
npm run dev       # Start development server
npm run build     # Build for production
npm run lint      # Run ESLint
npm run preview   # Preview production build
npm run test      # Run tests (after Vitest setup)
```

## Code Style

### TypeScript
- Strict mode enabled
- Explicit return types for public functions
- Interface over type for object shapes
- Readonly arrays and objects where applicable

### React
- Functional components only
- Custom hooks for logic separation
- CSS Modules for styling
- Props interfaces explicitly defined

### Testing
- Test files: `*.test.ts` or `*.test.tsx`
- Use `describe/it` blocks
- Test business logic in isolation

## Recent Changes

### 001-high-score (In Progress)
- Adding persistent leaderboard with localStorage
- New components: Leaderboard, NameEntryModal
- New hook: useLeaderboard
- New service: storage.ts

<!-- MANUAL ADDITIONS START -->
<!-- MANUAL ADDITIONS END -->
