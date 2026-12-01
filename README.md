# Async `{#each}` rows stop updating the DOM after rapid state changes

With `experimental.async`, changing state faster than the awaited promises resolve can permanently "wedge" the page. State keeps changing, but the DOM never updates again. Nothing is logged, and the main thread is idle.

It needs a keyed `{#each}` whose rows are kept across the change, with two `await`s per row that depend on the changed state:

```svelte
{#each itemsOf(selected) as item (item)}
  {@const first = await later(`${item}/${selected}`)}
  {@const second = await later(`${item}/${selected}`)}
  <pre>{first} {second}</pre>
{/each}
```

The full repro is [`src/routes/+page.svelte`](src/routes/+page.svelte).

## Versions

`svelte` 5.59.2, `@sveltejs/kit` 3.4.1, `@sveltejs/vite-plugin-svelte` 7.3.2, `vite` 8.4.0. Tested in Chromium on Windows 11.

## Steps

1. `bun install && bun run dev` (any package manager works), or open it on StackBlitz: `https://stackblitz.com/github/<owner>/<repo>`.
2. Click **Run stress test**, or hold <kbd>ArrowDown</kbd> for about 10 s. The test does the same thing: 300 increments 33 ms apart, then one more once things have settled.
3. Press <kbd>ArrowDown</kbd> again.

**Expected:** "Selected" and the rows show the latest value.

**Actual:** they freeze on an old value and never update again. The test prints `WEDGED`. It wedged on the first run in every page load we tried (6 of 6).

## Notes

- With one `await` per row, a single row, or unique ids per group so that rows are recreated, it did not wedge (0 of 5 runs each).
- Wrapping each row in a component and `<svelte:boundary>` (with or without `pending`) still wedges.
- We first hit this with SvelteKit `query.batch` remote functions, but plain `query` and plain promises wedge the same way.
- SSR is off (`src/routes/+layout.ts`) to keep hydration out of the picture.
