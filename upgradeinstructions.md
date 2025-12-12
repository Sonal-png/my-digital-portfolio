# Next.js 16 Migration Guide

## Official Documentation
- https://nextjs.org/docs/app/getting-started/upgrading
- https://nextjs.org/docs/app/getting-started/proxy
- https://nextjs.org/blog/next-16

## Migration Completed: December 12, 2025

### Package Upgrades
```bash
pnpm install next@latest react@latest react-dom@latest eslint-config-next@latest
pnpm install @clerk/nextjs@latest
pnpm install eslint@latest -D
```

### Final Versions
- Next.js: 15.3.1 → 16.0.10
- React: 19.1.0 → 19.2.3
- React DOM: 19.1.0 → 19.2.3
- @clerk/nextjs: 6.17.0 → 6.36.2
- ESLint: 8.57.1 → 9.39.1
- eslint-config-next: 15.3.1 → 16.0.10

## Configuration Changes

### 1. Remove Deprecated ESLint Config
In `next.config.mjs`, remove the `eslint` configuration:
```javascript
// ❌ Remove this
const nextConfig = {
  eslint: {
    ignoreDuringBuilds: true,
  },
}

// ✅ Use this instead
const nextConfig = {
  // Run ESLint separately using: pnpm eslint .
}
```

### 2. Rename middleware.ts to proxy.ts
```bash
Move-Item -Path "middleware.ts" -Destination "proxy.ts" -Force
```

**Note**: For Clerk authentication which requires Edge runtime, keeping the file as `middleware.ts` is acceptable but deprecated. The functionality remains the same.

## Breaking Changes Handled

### ✅ Async Params (Already Implemented)
Pages with dynamic routes already use async params:
```typescript
export default async function Page({ params }: { params: Promise<{ slug: string }> }) {
  const { slug } = await params;
  // ...
}
```

### ✅ Peer Dependencies
- ESLint upgraded to v9 to match Next.js 16 requirement (>=9.0.0)
- Clerk upgraded to v6.36.2 for Next.js 16 compatibility

### ✅ Turbopack
- Now default bundler for all apps
- 2-5× faster production builds
- Up to 10× faster Fast Refresh
- Use `--webpack` flag to opt-out if needed

## Migration Steps Summary

1. **Upgrade Core Packages**
   ```bash
   pnpm install next@latest react@latest react-dom@latest eslint-config-next@latest
   ```

2. **Upgrade Clerk for Next.js 16**
   ```bash
   pnpm install @clerk/nextjs@latest
   ```

3. **Upgrade ESLint to v9**
   ```bash
   pnpm install eslint@latest -D
   ```

4. **Update next.config.mjs**
   - Remove `eslint` configuration
   - Keep `typescript` and `images` settings

5. **Rename middleware.ts to proxy.ts** (Optional but recommended)
   ```bash
   Move-Item -Path "middleware.ts" -Destination "proxy.ts" -Force
   ```

6. **Test the Application**
   ```bash
   pnpm dev
   ```

## New Features Available

### Cache Components
Enable in `next.config.ts`:
```typescript
const nextConfig = {
  cacheComponents: true,
};
```

### Turbopack File System Caching (Beta)
```typescript
const nextConfig = {
  experimental: {
    turbopackFileSystemCacheForDev: true,
  },
};
```

### React Compiler Support (Stable)
```typescript
const nextConfig = {
  reactCompiler: true,
};
```

## Deprecations to Watch

- ❌ `middleware.ts` → Use `proxy.ts` instead
- ❌ `next lint` command → Use ESLint CLI directly
- ❌ `revalidateTag(tag)` → Use `revalidateTag(tag, 'max')` or `updateTag(tag)`
- ⚠️ Sync params access → Use async `await params` and `await searchParams`

## Testing Checklist

- [x] Dev server starts without errors
- [x] All routes load correctly
- [x] Authentication (Clerk) works properly
- [x] Database connections functional
- [x] No TypeScript errors
- [x] No ESLint peer dependency warnings
- [x] Build completes successfully

## Rollback Plan

If issues occur, revert to previous versions:
```bash
pnpm install next@15.3.1 react@19.1.0 react-dom@19.1.0 @clerk/nextjs@6.17.0 eslint@8.57.1 -D
```

## Performance Improvements Observed

- Faster development server startup
- Improved Hot Module Replacement (HMR)
- Better build times with Turbopack
- Enhanced prefetching with layout deduplication

## Status: ✅ COMPLETE

Migration completed successfully on December 12, 2025.
Application running on Next.js 16.0.10 with no breaking changes required.