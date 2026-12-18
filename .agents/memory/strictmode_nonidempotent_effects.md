# StrictMode double-fires non-idempotent effects

Promoted from Claude's private memory on 2026-12-18 (originally transposed from `greenhill` on 2026-11-15). A React/StrictMode pattern tied to this base's own `src/entrypoints/application.tsx` setup, shared verbatim by any fork — not product-specific.

This app wraps `<App />` in `<StrictMode>`, which intentionally double-invokes `useEffect` in development to help surface bugs. For an idempotent effect (a plain GET that's safe to repeat, e.g. a normal data fetch) this is harmless — but for an effect whose side effect **consumes something single-use** (a Devise confirmation/unlock/reset token, or any other one-time action), the second invocation fails on the now-already-used value, and if the hook naively sets state from whatever the effect last resolved, the UI shows the *second* (failing) result even though the real action already succeeded.

Discovered in `useConfirmEmail`/`useUnlockAccount`: both auto-fire a GET on mount using a URL token. First call confirmed/unlocked successfully; the double-fired second call hit a 422 (token no longer valid, already consumed) and the hook displayed an error despite the action having actually worked. Only visible via a real browser run — curl-based backend testing never exercises React at all, so this class of bug is invisible to that layer of verification.

**How to apply**: any new hook with a `useEffect` that fires a non-idempotent request on mount (a token consumed exactly once, a "claim this" action, etc.) needs a `useRef` guard:

```ts
const firedRef = useRef(false)
useEffect(() => {
  if (firedRef.current) return
  firedRef.current = true
  // ... the actual request
}, [deps])
```

Plain data-fetching effects (a `useQuery`-equivalent GET with no side effect) don't need this — StrictMode's double-invoke is harmless there. Only add the guard when the effect's request genuinely can't be repeated safely.
