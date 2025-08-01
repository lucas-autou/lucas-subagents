# AI Report Generator Project

## Project Overview
A sophisticated web application that allows users to interact with an AI agent through a chat interface. Based on the conversation, the system generates beautiful, professional reports that users can view, download, and export in various formats.

## Technical Stack
- **Frontend**: Next.js 14+ with App Router, TypeScript, Tailwind CSS
- **Database**: Supabase (PostgreSQL with real-time capabilities)
- **AI Integration**: Streaming API connections for conversational AI
- **Report Generation**: react-pdf for PDF exports, custom templates
- **Testing**: Puppeteer for visual regression and E2E tests
- **Architecture**: Monorepo with Turborepo

## Visual Identity
Aura Visual Identity

  Color Palette:
  - Primary (Cinnabar): #EC4E22 - Bold orange-red for energy and innovation
  - Secondary (Coral): #FFA850 - Warm orange for approachability
  - Accent (Violeta): #8850E2 - Deep purple for intelligence and
  sophistication
  - Gradient: Linear gradient (135deg) from Violeta → Cinnabar → Coral

  Typography:
  - Font Family: Figtree, Inter (fallback), sans-serif
  - Focus on clean, modern, and readable typefaces

  Design System:
  - Glassmorphism: Backdrop blur effects with semi-transparent white
  overlays
  - Border Radius: 0.75rem default for smooth, modern corners
  - Shadows: Soft shadows with brand color tints (e.g., Cinnabar glow on
  CTAs)
  - Animation: Smooth cubic-bezier transitions, fade-in and slide-up
  effects

  Component Patterns:
  - Gradient CTAs with hover lift effects
  - Glass cards for content containers
  - Focus rings in Cinnabar for accessibility
  - Mobile-first responsive design

  Brand Expression:
  Modern, sophisticated, and approachable - combining technical excellence
  (purple) with human warmth (orange tones).


## Project Structure
```
project-root/
├── apps/
│   └── web/                    # Next.js frontend application
├── packages/
│   ├── ui/                     # Shared UI components
│   ├── ai-client/              # AI service integration layer
│   ├── reports/                # Report generation engine
│   └── database/               # Supabase client and types
├── .claude/
│   ├── subagents/              # Specialized agent configurations
│   └── CLAUDE.md               # This file
├── supabase/
│   ├── migrations/             # Database migrations
│   └── functions/              # Edge functions
└── tests/
    ├── e2e/                    # End-to-end tests
    └── visual/                 # Visual regression tests
```

## Subagent Architecture

### Available Subagents
1. **frontend-developer**: Handles all Next.js/React development
2. **ai-integration-engineer**: Manages AI service connections and streaming
3. **report-designer**: Creates report templates and generation logic
4. **database-architect**: Designs Supabase schema and handles data operations
5. **visual-qa-tester**: Runs automated tests and provides UI feedback

### Workflow Patterns
- **Feature Development**: Primary → Database → Frontend → AI Integration → QA
- **Bug Fixes**: QA identifies issue → Primary assigns → Specialist fixes → QA verifies
- **Report Features**: AI Engineer prepares data → Report Designer creates template → Frontend integrates

## Development Guidelines

### Code Standards
- TypeScript strict mode enabled
- ESLint + Prettier for code formatting
- Conventional commits for version control
- Component-driven development with Storybook (if applicable)

### Testing Strategy
- Unit tests for business logic
- Integration tests for API endpoints
- Visual regression tests with Puppeteer
- Automated QA feedback loop after each feature

### Performance Goals
- Lighthouse score > 90 for all metrics
- First contentful paint < 1.5s
- Time to interactive < 3s
- Bundle size optimized with code splitting

## Current Sprint
[Active tasks will be tracked here]

## Key Features
1. **Chat Interface**
   - Real-time streaming responses
   - Conversation history
   - Context management

2. **Report Generation**
   - Multiple templates
   - PDF/HTML/Markdown exports
   - Custom styling based on conversation

3. **Data Persistence**
   - User authentication
   - Conversation storage
   - Report archives

4. **Auto-Iteration System**
   - Visual QA runs after each feature
   - Automated issue detection
   - Self-healing deployment

## Environment Variables
```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_KEY=
AI_SERVICE_API_KEY=
```

## Commands
```bash
# Development
npm run dev          # Start development server
npm run build        # Build for production
npm run test         # Run test suite
npm run test:e2e     # Run E2E tests
npm run test:visual  # Run visual tests

# Database
npm run db:migrate   # Run migrations
npm run db:seed      # Seed database
npm run db:types     # Generate TypeScript types
```

## Notes for Agents
- Always check this file for project context
- Update this file when making architectural decisions
- Coordinate through task handoffs documented here
- Visual QA should run automatically after feature completion
