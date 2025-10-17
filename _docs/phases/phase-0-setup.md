# Phase 0: Setup

**Status**: Barebones
**Goal**: Create a minimal running framework that can be deployed but isn't fully functional
**Duration**: 1-2 hours
**Outcome**: A Next.js app running on Vercel with basic structure in place

---

## Overview

This phase establishes the foundational project structure without implementing any real features. The result is a deployable skeleton that demonstrates the tech stack is working but doesn't perform the core summarization function yet.

**What Works After This Phase:**
- Next.js app runs locally
- Basic page renders (placeholder content)
- Tailwind CSS is configured
- TypeScript compiles without errors
- App deploys to Vercel successfully

**What Doesn't Work:**
- No actual summarization functionality
- No API routes
- No real UI components
- No external API integrations

---

## Features & Tasks

### Feature 1: Initialize Next.js Project

**Steps:**
1. Run `npx create-next-app@latest podcast-manager --typescript --tailwind --app --no-src-dir`
2. Select options: TypeScript ✓, ESLint ✓, Tailwind ✓, App Router ✓, No src directory
3. Install additional dependencies: `npm install lucide-react zod`
4. Verify app runs with `npm run dev` and shows default Next.js page
5. Commit initial setup: "Initialize Next.js 14 project with TypeScript and Tailwind"

**Deliverable**: Working Next.js app on `localhost:3000`

---

### Feature 2: Configure Project Structure

**Steps:**
1. Create directory structure: `mkdir -p components/ui lib types config`
2. Create placeholder files with headers:
   - `lib/utils.ts` (with `cn` utility for Tailwind)
   - `types/index.ts` (empty with header comment)
   - `config/constants.ts` (with placeholder constants)
3. Set up path aliases in `tsconfig.json` (`@/` pointing to root)
4. Update `.gitignore` to include `.env*.local`
5. Commit: "Set up project directory structure and path aliases"

**Deliverable**: Organized folder structure following project-rules.md

---

### Feature 3: Install and Configure ShadCN

**Steps:**
1. Run `npx shadcn-ui@latest init` (select base color: Slate, CSS variables: yes)
2. Add initial components: `npx shadcn-ui@latest add button input card`
3. Verify `components/ui/` contains button.tsx, input.tsx, card.tsx
4. Update `tailwind.config.js` with theme extensions from theme-rules.md
5. Commit: "Configure ShadCN UI with base components"

**Deliverable**: ShadCN components ready to use

---

### Feature 4: Configure TypeScript Strict Mode

**Steps:**
1. Update `tsconfig.json` with strict settings:
   - `"strict": true`
   - `"noImplicitAny": true`
   - `"strictNullChecks": true`
2. Add custom type definitions to `types/index.ts` (placeholder interfaces)
3. Run `npx tsc --noEmit` to verify no type errors
4. Configure Prettier: create `.prettierrc` with settings from tech-stack.md
5. Commit: "Configure TypeScript strict mode and Prettier"

**Deliverable**: Type-safe project with consistent formatting

---

### Feature 5: Create Placeholder Homepage

**Steps:**
1. Update `app/page.tsx` with basic layout (centered container, placeholder text)
2. Add Inter font using `next/font/google` in `app/layout.tsx`
3. Update `app/globals.css` with Tailwind directives and theme variables
4. Create a simple placeholder UI showing "Podcast Manager - Coming Soon"
5. Commit: "Create placeholder homepage with branding"

**Deliverable**: Styled homepage with proper fonts and layout

---

### Feature 6: Environment Variables Setup

**Steps:**
1. Create `.env.example` with placeholder variables:
   - `OPENAI_API_KEY=your_openai_api_key_here`
2. Create `.env.local` (gitignored) with actual placeholders
3. Add environment variable type safety in `config/constants.ts`
4. Document environment setup in root `README.md`
5. Commit: "Set up environment variables and README"

**Deliverable**: Environment configuration template

---

### Feature 7: Initial Vercel Deployment

**Steps:**
1. Create GitHub repository and push code
2. Connect repository to Vercel account
3. Configure build settings (auto-detected for Next.js)
4. Add environment variables in Vercel dashboard (placeholders for now)
5. Deploy and verify app is accessible at Vercel URL

**Deliverable**: Live app on Vercel (placeholder content only)

---

## Success Criteria

- [ ] `npm run dev` starts the app without errors
- [ ] `npm run build` completes successfully
- [ ] TypeScript compiles without errors (`npx tsc --noEmit`)
- [ ] App is deployed to Vercel and accessible
- [ ] Tailwind classes render correctly
- [ ] ShadCN components are available
- [ ] Git repository is initialized with clean commit history

---

## File Checklist

After Phase 0, your project should have:

```
podcast-manager/
├── _docs/               # Planning documents
├── app/
│   ├── layout.tsx      # With Inter font configured
│   ├── page.tsx        # Placeholder homepage
│   ├── globals.css     # Tailwind + theme variables
│   └── favicon.ico
├── components/
│   └── ui/             # ShadCN components (button, input, card)
├── lib/
│   └── utils.ts        # cn utility
├── types/
│   └── index.ts        # Placeholder types
├── config/
│   └── constants.ts    # Placeholder constants
├── .env.local          # Gitignored
├── .env.example        # Committed
├── .gitignore
├── .prettierrc
├── tailwind.config.js  # Configured with theme
├── tsconfig.json       # Strict mode enabled
├── next.config.js
├── package.json
└── README.md
```

---

## Testing Phase 0

1. **Local development**: Run `npm run dev` and visit `localhost:3000`
2. **TypeScript**: Run `npx tsc --noEmit` (should have 0 errors)
3. **Build**: Run `npm run build` (should complete successfully)
4. **Deployment**: Visit Vercel URL (should show placeholder page)
5. **Styling**: Verify Tailwind classes work and fonts load correctly

---

## Common Issues & Solutions

**Issue**: ShadCN installation fails
**Solution**: Ensure Node.js is v18+ and npm is up to date

**Issue**: TypeScript errors after strict mode
**Solution**: Add explicit types to all function parameters and return values

**Issue**: Vercel deployment fails
**Solution**: Check build logs, ensure all dependencies are in package.json

**Issue**: Tailwind styles not applying
**Solution**: Verify `globals.css` is imported in `layout.tsx`

---

## Next Phase

Once Phase 0 is complete, proceed to **Phase 1: MVP** where we'll implement the core summarization functionality.
