# Agent Instructions for my-app

This document defines coding standards and best practices for LLMs working on this project. Detailed guidance is provided in separate markdown files within the `/docs` directory. ALWAYS refer to the relevant .md file BEFORE generating any code:

## Quick Reference

- **Framework**: Next.js 16+ with TypeScript 5
- **Frontend**: React 19, Tailwind CSS, shadcn/ui
- **Backend**: Drizzle ORM with Neon PostgreSQL
- **Authentication**: Clerk
- **Code Quality**: ESLint, TypeScript strict mode

## General Principles

### 1. Type Safety First

- Always use explicit types, avoid `any`
- Leverage TypeScript strict mode
- Use discriminated unions for complex state
- Export types from type definition files

### 2. Component Design

- Prefer functional components with hooks
- Separate server components (default in Next.js 13+) from client components
- Use composition over inheritance
- Keep components focused and reusable

### 3. Code Quality

- Follow ESLint rules without exceptions
- Maintain consistent formatting and naming
- Write self-documenting code with clear intent
- Add comments only for "why", not "what"

### 4. Accessibility & Performance

- Follow Web Content Accessibility Guidelines (WCAG)
- Use semantic HTML and ARIA attributes
- Optimize images with Next.js Image component
- Minimize client-side JavaScript

### 5. File Organization

- Group related functionality together
- Keep component directories close to usage
- Separate concerns: components, hooks, utilities, types
- Use index.ts for clean imports

## When Working on This Project

### Before Writing Code

1. Review the relevant documentation file listed above
2. Check existing patterns in the codebase
3. Understand the component hierarchy and data flow
4. Consider TypeScript types upfront

### During Development

1. Follow the specific guidelines in related documentation files
2. Use the established patterns and examples
3. Run `npm run lint` to check for ESLint violations
4. Verify TypeScript compilation with strict mode

### Before Committing

1. Ensure all types are properly defined
2. Check that no `any` types are used without justification
3. Verify ESLint passes without warnings
4. Test changes in development environment

## Quick Commands

```bash
# Development
npm run dev          # Start development server

# Quality Checks
npm run lint         # Check code quality with ESLint
npm run build        # Build and check TypeScript compilation

# Database
npx drizzle-kit push # Push schema changes to database
```

## Key Technologies Overview

### Next.js 16+

- App Router (app/ directory)
- Server Components by default
- Optimized image handling
- Built-in middleware support

### React 19

- Improved hooks system
- Better error boundaries
- Suspense for data loading
- No legacy Context API required

### TypeScript 5

- Strict null checking enabled
- Strict mode active
- Template literal types support
- Const type parameters

### Tailwind CSS 4

- Powerful utility-first CSS
- CSS Variables for theming
- Mobile-first responsive design
- Dark mode support built-in

### Drizzle ORM

- Type-safe SQL queries
- Automatic schema generation
- Migration management
- Relation queries

## Special Notes

- **No JavaScript without purpose**: Minimize client-side JS; use Server Components
- **Accessibility matters**: All interactive elements must be keyboard accessible
- **Performance conscious**: Lazy load where possible, code split appropriately
- **Type everything**: Types are not optional; they provide safety and documentation
- **Clerk for Auth**: Use Clerk's React hooks and middleware for authentication

## File Structure Example

```
project-root/
├── app/                      # Next.js App Router
│   ├── (auth)/              # Route groups for organization
│   ├── api/                 # API routes
│   ├── layout.tsx           # Root layout
│   └── page.tsx             # Home page
├── components/              # Reusable components
│   ├── ui/                  # shadcn/ui components
│   └── [...]/               # Feature components
├── db/                      # Database configuration
│   ├── schema.ts           # Drizzle schema definitions
│   └── index.ts            # DB client initialization
├── lib/                     # Utilities and helpers
│   └── utils.ts            # Common utility functions
├── docs/                    # Documentation (this guide)
└── [config files]           # TypeScript, ESLint, etc.
```

---

**Last Updated**: 2026-06-12  
For questions or clarifications, refer to the specific documentation files in the `/docs` directory.
