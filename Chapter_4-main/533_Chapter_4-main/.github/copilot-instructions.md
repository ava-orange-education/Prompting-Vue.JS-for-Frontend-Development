# Copilot Instructions for my-vue-app

## Build, Test, and Lint Commands

### Development
```bash
npm run dev          # Start dev server with hot-reload
```

### Build
```bash
npm run build        # Type-check and build for production
npm run build-only   # Build without type-checking
npm run type-check   # Run type-checking only
```

### Preview
```bash
npm run preview      # Preview production build locally
```

### Formatting
```bash
npm run format       # Format all source files with Prettier
npm run format:check # Check if files are formatted
```

## Architecture

This is a Vue 3 + TypeScript + Vite project using Composition API with `<script setup>` syntax.

### Key Structure
- **Entry point**: `src/main.ts` creates the Vue app and mounts it
- **Root component**: `src/App.vue` is the top-level component
- **Components**: Located in `src/components/`, use PascalCase naming (e.g., `HelloWorld.vue`, `TheWelcome.vue`)
- **Assets**: Static files in `src/assets/`, including CSS and images
- **Type definitions**: `env.d.ts` provides TypeScript support for `.vue` imports

### Build Configuration
- **Vite config**: `vite.config.ts` includes Vue plugin and devtools
- **Path alias**: `@/` maps to `src/` directory for imports
- **TypeScript**: Project uses composite TypeScript configuration split across:
  - `tsconfig.json` (references)
  - `tsconfig.app.json` (app code)
  - `tsconfig.node.json` (build tooling)

## Key Conventions

### Component Authoring
- Use `<script setup lang="ts">` for Composition API components
- Use `<style scoped>` for component-specific styles
- Component files use PascalCase names matching the component name

### TypeScript
- Type-checking runs via `vue-tsc` (not standard `tsc`)
- The `vue-tsc --build` command respects the composite TypeScript project structure

### Imports
- Use `@/` alias for imports from `src/` (e.g., `import Component from '@/components/Component.vue'`)
- Vue devtools plugin is enabled in development for enhanced debugging

### Node Version
- Requires Node.js `^20.19.0` or `>=22.12.0`
