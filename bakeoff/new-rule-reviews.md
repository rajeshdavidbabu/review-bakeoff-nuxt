# Reviews with the new rule, unedited

These are the 22 reviews that our reviewer (Claude with our own instructions) wrote with the new rule: two runs for each of the 11 pull requests in this repository. They were written on 26 December 2026 and are not posted on the pull requests. The text of each review is unedited, and nothing was left out. Only the heading above each review was added.

The grades are in [RESULTS.md](../RESULTS.md). The rule and the prompt are in [METHOD.md](https://github.com/rajeshdavidbabu/ledgerlite-demo/blob/main/bakeoff/METHOD.md).

## Contents

- PR #1 Refactor the island response and improve island rendering: [run 1](#pr-1-run-1), [run 2](#pr-1-run-2)
- PR #2 Expose `useLink` from the NuxtLink component: [run 1](#pr-2-run-1), [run 2](#pr-2-run-2)
- PR #3 Use a single synced asyncData instance per key: [run 1](#pr-3-run-1), [run 2](#pr-3-run-2)
- PR #4 Add a `handleCors` helper to `nuxt/server`: [run 1](#pr-4-run-1), [run 2](#pr-4-run-2)
- PR #5 Align Nuxt's server error handler with Nitro's default handler: [run 1](#pr-5-run-1), [run 2](#pr-5-run-2)
- PR #6 Add an abortController option to useAsyncData: [run 1](#pr-6-run-1), [run 2](#pr-6-run-2)
- PR #7 Move dev-server CORS handling into the Nitro builder: [run 1](#pr-7-run-1), [run 2](#pr-7-run-2)
- PR #8 Move the Nuxt renderer to a fetch-style handler: [run 1](#pr-8-run-1), [run 2](#pr-8-run-2)
- PR #9 Add a `serialize` option to keep async data out of the payload: [run 1](#pr-9-run-1), [run 2](#pr-9-run-2)
- PR #10 Forward request headers with useRequestFetch: [run 1](#pr-10-run-1), [run 2](#pr-10-run-2)
- PR #11 Add an experimental pure Vite server mode: [run 1](#pr-11-run-1), [run 2](#pr-11-run-2)

---

## PR 1, run 1

[Pull request #1](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/1): Refactor the island response and improve island rendering. Model: claude-opus-5-5.

I've finished reading the diff and checking the call sites. Here is the review.

## Summary
The PR changes how server components (islands) return their data. The island response now carries `slots` (props and fallback HTML for each slot) and `components` (chunk, props and HTML for each `nuxt-client` component). These replace the old `chunks`, `props`, `teleports` and slot data encoded in HTML attributes. The `nuxt-ssr-*` attributes become `data-island-uid`, `data-island-slot` and `data-island-client`. `NuxtTeleportSsrClient` is renamed to `NuxtTeleportIslandClient`, and slot rendering moves into a new `NuxtTeleportIslandSlot` wrapper that the islands transform adds. `NuxtIsland` now renders through two `withMemo` blocks, one for the static HTML and one for the teleports. The renderer merges the slot and client teleport replacements into `replaceIslandTeleports`.

No blast-radius list is needed: the PR moves no money numbers and changes no access rules.

## Findings
- **[Blocker]** `packages/nuxt/src/core/runtime/nitro/renderer.ts:639` [general/wrong-result]: The client-component regex is no longer limited to one island's uid. The old code required the match to sit inside `nuxt-ssr-component-uid="${uid}"`. The new regex matches only ` data-island-client="${clientId}"`. The `clientId` comes from the transform (`Counter-<hash>`) and is the same for every instance of the same island. On a page that renders the same island with a `nuxt-client` child twice, both teleports (`uid=A;client=Counter-x` and `uid=B;client=Counter-x`) are put into the first match. The first island gets the client component's HTML twice and the second gets none. The slot branch just below (line 648) does include the uid.
  Fix: Match on ` data-island-uid="${uid}" data-island-client="${clientId}"[^>]*>`, as the client-side regex in `nuxt-island.ts:126` already does.

- **[Blocker]** `packages/nuxt/src/app/components/nuxt-island.ts:247` [general/wrong-result]: Slots of a lazy island that was rendered on the server never get teleported on the client. Because of operator precedence, the condition reads as `(import.meta.server || props.lazy) ? canTeleport : …`, so a lazy island on the client depends only on `canTeleport`. That flag starts as `import.meta.server`, which is `false` on the client, and only the `nextTick` inside `fetchComponent` sets it to `true`. When a `<NuxtIsland lazy>` was rendered on the server and is now hydrating, the setup code takes the `loadComponents` branch (line 228) and never calls `fetchComponent`. The `onMounted` callback only increments `teleportKey`. Result: the hydrated DOM does not match what the server rendered, and the parent's slot content and client components never become interactive. Before this PR, `mounted || isHydrating` covered this case.
  Fix: Set `canTeleport = true` in `onMounted`, or use `(import.meta.server || (props.lazy ? canTeleport : (mounted.value || nuxtApp.isHydrating)))` and set `canTeleport` on mount for lazy islands that hydrate.

- **[Warning]** `packages/nuxt/src/app/components/nuxt-island.ts:135` and `:252`: Two crashes or wrong outputs when `payloadSlots` has no entry for a slot that appears in the HTML. This can happen with a remote `source` island served by an older server, or when the payload entry is missing during hydration.
  - Line 135: `full + payloadSlots[slotName]?.fallback ?? ''` is parsed as `(full + undefined) ?? ''`, so the literal text `undefined` is inserted into the HTML.
  - Line 252: `payloadSlots[slot].props?.length` throws a TypeError because only `.props` is optional-chained, not `payloadSlots[slot]`.

  Fix: Write `full + (payloadSlots[slotName]?.fallback ?? '')` and `payloadSlots[slot]?.props?.length`.

- **[Warning]** `packages/nuxt/src/app/components/nuxt-island.ts:169-170`: On every refetch, `payloadSlots` and `payloadComponents` are filled with `Object.assign` but never cleared. If a prop change makes the island stop rendering a `nuxt-client` component or a slot, the old entry stays. `NuxtIsland` then keeps creating a Teleport to a `[data-island-client="…"]` target that no longer exists, which mounts the stale component or logs a "Failed to locate Teleport target" warning.
  Fix: Empty both objects (delete their keys) before assigning the new `res.slots` and `res.components`.

- **[Warning]** `packages/nuxt/src/components/islandsTransform.ts:83`: The regex `/:?key="[^"]"/g` matches only a one-character value, because the quantifier is missing. Real keys such as `:key="item.id"` are not stripped from the slot fallback before it is wrapped in `wrapWithVForDiv`. This defeats the purpose of the line.
  Fix: Use `/:?key="[^"]*"/g`.

- **[Warning]** `packages/nuxt/src/components/islandsTransform.ts:82`: The slot's attributes are rebuilt as `name="value"`, always with double quotes. A binding written in single quotes that contains double quotes, such as `:data='{"a":1}'`, therefore produces a broken template.
  Fix: Escape `"` in the value as `&quot;`, or slice the original start tag from `code` instead of rebuilding it.

- **[Nit]** `packages/nuxt/src/components/islandsTransform.ts:36`: The component is imported and used as `NuxtTeleportSsrSlot`, but the file is `nuxt-teleport-island-slot` and the component's `name` is `NuxtTeleportIslandSlot`. This goes against the rename the PR is making.
  Fix: Import and use it as `NuxtTeleportIslandSlot`, and update the snapshots.

- **[Nit]** `packages/nuxt/src/app/components/nuxt-island.ts:245`: `isKeyOdd` is true when `teleportKey` is even. The comment on line 241 also has a typo ("should away be triggered").
  Fix: Rename it to `isKeyEven`, or just use a `teleportKey % 2` check, and correct the comment to "always".

- **[Nit]** `packages/nuxt/src/app/components/nuxt-teleport-island-slot.ts:3-21`: The indentation is inconsistent, there is trailing whitespace, and `if(` has no space. Lint should normally catch this.
  Fix: Run the formatter on the file.

VERDICT: REQUEST CHANGES

---

## PR 1, run 2

[Pull request #1](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/1): Refactor the island response and improve island rendering. Model: claude-opus-5-5.

I found two Blockers and three Warnings, so I'm requesting changes.

## Summary
This PR changes the island (server component) response so that `chunks`, `props` and `teleports` are replaced by structured `components` (chunk, props and html for each client component) and `slots` (props and fallback html). It renames `NuxtTeleportSsrClient` to `NuxtTeleportIslandClient` and adds `NuxtTeleportIslandSlot`, which records slot props and teleports the slot fallback on the server. The `nuxt-ssr-*` attributes become `data-island-uid`, `data-island-slot` and `data-island-client`. `replaceServerOnlyComponentsSlots` and `replaceClientTeleport` are merged into `replaceIslandTeleports`. `NuxtIsland` now builds its render output with `withMemo` and a `teleportKey` counter.

No blast-radius list: the change moves no money number and changes no access check. I searched the repo for the old names (`nuxt-ssr-*`, `chunks`, `propsData`, `getSlotProps`, `NuxtTeleportSsrClient`) and found nothing still using them.

## Findings
- **[Blocker]** `packages/nuxt/src/core/runtime/nitro/renderer.ts:755`: [general/wrong-result] The client-component regex no longer includes the island uid (` data-island-client="${clientId}"[^>]*>`). The old code limited it to the enclosing `nuxt-ssr-component-uid`. `clientId` is `${node.name}-${hash(id + loc)}` (`islandsTransform.ts:111-113`), so every instance of the same island on a page has the same id. Only the teleport key differs (`uid=<uid>;client=<id>`). Concrete input: a page that renders `<ServerWithClient />` twice with `selectiveClient` on. `html.replace` runs once per teleport key and always hits the first matching div. The first instance gets the client HTML twice and the second gets none. The slot branch just below (line 764) does include the uid, so only the client branch is affected.
  Fix: match on the uid as well, as the slot branch does: `` new RegExp(` data-island-uid="${uid}" data-island-client="${clientId}"[^>]*>`) ``.
- **[Blocker]** `packages/nuxt/src/app/components/nuxt-island.ts:255-299`: [general/wrong-result] The slot teleports are wrapped in `withMemo([teleportKey.value], …, _cache, 1)`. `createVNode(Teleport, …, { default })` calls the slot function immediately, while the memo block is built. So parent state that the slot content reads is tracked by NuxtIsland's render effect. When that state changes, the render runs again, `withMemo` returns the cached vnode because `teleportKey` has not changed, and Vue skips the patch (`n1 === n2`). The slot content stays frozen at its first value. Concrete input: in `test/fixtures/basic/pages/islands.vue:68`, `<Counter :multiplier="testCount" />` sits inside a `LongAsyncComponent` slot. Changing `testCount` in the parent would no longer reach `Counter`. The e2e test only clicks the counter's own button, which keeps its state inside `Counter`, so the test does not catch this.
  Fix: take the slot teleports out of `withMemo`, or memoize only the client-component teleports and render the slot teleports on every pass.
- **[Warning]** `packages/nuxt/src/app/components/nuxt-island.ts:159`: In `full + payloadSlots[slotName]?.fallback ?? ''`, `+` binds tighter than `??`. The `?? ''` never applies, and the literal text `undefined` is inserted after the slot div whenever `payloadSlots` has no entry for a slot that the HTML declares. That can happen with a remote island (`source`) served by a different Nuxt version, or with cached or prerendered responses from before this change. The same missing entry also throws at `nuxt-island.ts:266`, because `payloadSlots[slot].props` has no optional chaining.
  Fix: `full + (payloadSlots[slotName]?.fallback ?? '')` and `payloadSlots[slot]?.props?.length`.
- **[Warning]** `packages/nuxt/src/app/components/nuxt-island.ts:189-190`: On each refetch, `Object.assign(payloadSlots, res.slots)` and `Object.assign(payloadComponents, res.components)` merge into the old objects and never remove entries. If a `nuxt-client` component disappears after the props change (for example behind `v-if`), its old entry stays. The render loop at lines 280-291 then keeps creating Teleports to a target that no longer exists, which gives Vue warnings and a component that never mounts. On the server or remote path, the stale HTML is also matched again at lines 146-150.
  Fix: clear both objects before assigning the new response, for example by deleting their keys first, or store them in a `shallowRef` that you replace on each fetch.
- **[Warning]** `packages/nuxt/src/components/islandsTransform.ts:83`: The regex `/:?key="[^"]"/g` matches only a key value that is one character long, because it is missing `*`. Any real `:key="item.id"` on fallback children is not stripped, even though the code is meant to remove it.
  Fix: `/:?key="[^"]*"/g`.
- **[Nit]** `packages/nuxt/src/components/islandsTransform.ts:36`: The component is defined as `NuxtTeleportIslandSlot` but is imported and used in generated templates as `NuxtTeleportSsrSlot`. This brings back the "Ssr" naming that the PR removes everywhere else.
  Fix: import and emit it as `NuxtTeleportIslandSlot`.
- **[Nit]** `packages/nuxt/src/app/components/nuxt-island.ts:254`: The comment has a typo ("should away be triggered"). The `isKeyOdd` variable is true when the key is even.
  Fix: change it to "should always be triggered" and rename the variable to `useDivPrefix`, or to something else that says what it controls.

VERDICT: REQUEST CHANGES

---

## PR 2, run 1

[Pull request #2](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/2): Expose `useLink` from the NuxtLink component. Model: claude-opus-5-5.

## Summary
The PR moves NuxtLink's link logic (resolving `to`/`href`, the trailing slash, the base URL, and deciding whether a link is external) into a `useNuxtLink(props)` function. It exposes that function as `NuxtLink.useLink`, the same way vue-router exposes `RouterLink.useLink`. Inside, it calls vue-router's `useLink` when a real `RouterLink` is registered. Otherwise it falls back to simple computed values (the router stub in `packages/nuxt/src/app/plugins/router.ts:197` has no `useLink`). The component's `setup` now uses this function, `href` is now a computed, and the `""` → `null` conversion moved to the external `<a>` render. A fixture page, a plugin that registers an alias, and four tests cover reading `useLink` from an import, from `resolveComponent` and from `resolveDynamicComponent`.

Blast radius: not required. The PR changes no money number and no access rule.

## Findings
- **[Blocker]** `packages/nuxt/src/app/components/nuxt-link.ts:150`: `[general/wrong-result]` vue-router's `useLink` gets `{ ...props, to: to.value }`, which is a copy taken once when the function runs, not a reactive value. So the `route`, `isActive` and `isExactActive` it returns never update when the `to`/`href` prop changes. Meanwhile `href` (line 138) does update, so the object `useLink` returns ends up with a `href` and a `route` that disagree. This hits the main use case in the description: a custom link component that passes its own reactive props into `NuxtLink.useLink(props)`. If `to` changes from `/a` to `/b`, `href` becomes `/b` but `route.value.path` and `isActive` still describe `/a`. The fixture only passes a fixed object, so the tests miss it. The copy also reads `to.value` eagerly for every NuxtLink, which calls `checkPropConflicts` and `router.resolve` at setup time.
  Fix: pass the computed itself: `useBuiltinLink?.({ ...props, to })` (vue-router 4.3 accepts `MaybeRef<RouteLocationRaw>`). Add a test where `to` changes after mount.
- **[Blocker]** `packages/nuxt/src/app/components/nuxt-link.ts:390`: `[general/wrong-result]` The new `href` computed no longer turns `""` into `null`. The old inline code ended with `to.value || null`; now only the plain `<a>` render at the end of the component does it. The `custom` slot now gets `href: ""` where it used to get `null`. Example: `<NuxtLink custom v-slot="{ href }"><a :href="href">…</a></NuxtLink>` with no `to`/`href` counts as external (`to.value === ''`). It used to render no `href` attribute and now renders `href=""`, which links to the current page. The same `""` now reaches `navigateTo` in `navigate` (line 185) where `null` used to.
  Fix: keep the conversion inside the computed (`: to.value || null`) or apply it in the slot props, as before.
- **[Warning]** `packages/nuxt/src/app/components/nuxt-link.ts:148`: vue-router's `useLink` now runs for every NuxtLink, including external ones (`https://…`, `//cdn…`, `mailto:`, `target="_blank"`). Before this PR, external links never touched the router. In a dev browser, vue-router's `useLink` evaluates `route` through its devtools `watchEffect`, so `router.resolve` runs on an absolute URL. That probably logs a "No match found for location" warning per external link and adds wasted resolves. I could not run it, so this is plausible, not shown.
  Fix: call `useBuiltinLink` only for internal links, for example `isExternal.value ? undefined : useBuiltinLink?.({ ...props, to })`, or check it lazily inside computeds.
- **[Warning]** `packages/nuxt/src/app/components/nuxt-link.ts:185`: The `navigate` from `useLink` claims to match vue-router's `useLink` (the `satisfies ReturnType<typeof useLink>`), but it does not behave the same way. It ignores the click event, so no `preventDefault` or modifier-key handling. It also drops what `navigateTo` returns: `async` plus `await` with nothing returned resolves to `undefined` instead of a `NavigationFailure`. A custom component written the vue-router way, `<a :href="href" @click="navigate">`, will both route on the client and let the browser follow the link, causing a full page reload.
  Fix: accept `e?: MouseEvent`, apply vue-router's event guard (skip on meta/ctrl/shift/alt, non-left click, `target="_blank"` or default prevented; otherwise call `e.preventDefault()`), and `return navigateTo(...)`.
- **[Nit]** `packages/nuxt/src/app/components/nuxt-link.ts:182`: When there is no router, the fallback `isActive`/`isExactActive` compare `to.value` with `currentRoute.value.path`. They are always `false` when `to` is a route object. Both also give the same answer, so `isActive` never matches child routes.
  Fix: compare against `href.value` or a resolved path, and give `isActive` a prefix match.

VERDICT: REQUEST CHANGES

---

## PR 2, run 2

[Pull request #2](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/2): Expose `useLink` from the NuxtLink component. Model: claude-opus-5-5.

## Summary
The PR moves NuxtLink's link logic (resolving `to`/`href`, deciding whether a link is external, and `navigate`) into a `useNuxtLink(props)` function. That function is exposed as `NuxtLink.useLink`, like vue-router's `RouterLink.useLink`. NuxtLink's `setup` now calls it too. `useLink` wraps vue-router's own `useLink` to get `route`, `isActive` and `isExactActive`. New e2e tests cover the import, `resolveComponent` and `resolveDynamicComponent` paths.

No blast-radius list is needed: the change doesn't touch money numbers or access control. No REVIEW.md, CLAUDE.md, AGENTS.md or `.claude/**` files are changed.

## Findings
- **[Blocker]** `packages/nuxt/src/app/components/nuxt-link.ts:149`: `[general/wrong-result]` vue-router's `useLink` gets `{ ...props, to: to.value }`, a plain copy taken once. vue-router computes `route`, `isActive` and `isExactActive` from `unref(props.to)`, so all three stay tied to the first `to`. Example: a custom link component calls `NuxtLink.useLink(props)` and its parent later changes `to` from `/a` to `/b`. `href` updates to `/b`, because the Nuxt side reads `props` reactively. But `route.value.path` stays `/a`, and `isActive` describes `/a`, so the active styling on that link is wrong. The spread also copies every other prop once, so later changes to `replace` and the other props are lost too.
  Fix: pass the computed ref, not its value: `useBuiltinLink?.({ ...props, to })`. vue-router's `useLink` accepts `MaybeRef` for `to`. If you need the other props to stay reactive as well, pass a `reactive`/getter-based object instead of a spread.

- **[Blocker]** `packages/nuxt/src/app/components/nuxt-link.ts:390`: `[general/wrong-result]` The old render code turned an empty `to` into `null` (`to.value || null`) before passing `href` to the custom slot. The new `href` computed (line 140–145) returns `to.value` unchanged, and only the plain `<a>` branch at line 418 adds `|| null`. So `<NuxtLink custom v-slot="{ href }"><a :href="href">…</a></NuxtLink>` with no `to`/`href` now gets `href === ''` instead of `null`. Vue renders that as `href=""`, a link to the current page, where before no `href` attribute was rendered. Callers of the new `useLink` see the same `''`.
  Fix: return `to.value || null` from the external branch of the `href` computed, as the old code did. Then drop the duplicate `|| null` at line 418.

- **[Warning]** `packages/nuxt/src/app/components/nuxt-link.ts:287`: `setup` now calls `useNuxtLink` for every NuxtLink, which runs vue-router's `useLink` even for external links and empty `to`. `setup` then discards the result (`route`/`isActive` are never destructured). In dev in the browser, vue-router's `useLink` registers a devtools `watchEffect` that reads `route.value` straight away. That calls `router.resolve('https://…')` or `router.resolve('')`, which would log vue-router's "Invalid value for prop `to`" / "No match found" warnings for each external link and adds work for every link. I didn't run this, so it's plausible, not shown.
  Fix: in `setup`, skip the vue-router call. For example, split out an internal helper without the `useBuiltinLink` call, or create the vue-router link lazily. Also don't call vue-router's `useLink` when `isExternal` is true; use the fallbacks instead.

- **[Warning]** `packages/nuxt/src/app/components/nuxt-link.ts:183`: For an external `to` (e.g. `https://example.com`) when vue-router's `RouterLink` is present, `route` comes from `router.resolve(externalUrl)`, a route that doesn't match the URL. `isActive`/`isExactActive` are also computed against the router. The same link's `href` is the external URL, so `useLink` consumers get a `route` that disagrees with it. The non-router fallback `isActive` (line 182) compares `to.value === path`, which is always false when `to` is a route object.
  Fix: when `isExternal.value` is true, return a `route` built from `parseURL(href)`, as the custom slot already does (lines 392–407), with `isActive`/`isExactActive` false. Compare against the resolved `href`, or `router.resolve(to).path`, rather than the raw `to`.

- **[Nit]** `packages/nuxt/src/app/components/nuxt-link.ts:421`: `useLink` is added to the component options, but the cast `as unknown as DefineComponent<NuxtLinkProps>` hides it from the public type. TypeScript users can't call `NuxtLink.useLink(...)` without casting, and the fixture works around this with `'useLink' in NuxtLink` / `as any`.
  Fix: cast to `DefineComponent<NuxtLinkProps> & { useLink: typeof useNuxtLink }`.

VERDICT: REQUEST CHANGES

---

## PR 3, run 1

[Pull request #3](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/3): Use a single synced asyncData instance per key. Model: claude-opus-5-5.

## Summary
The PR makes every `useAsyncData`/`useFetch` call with the same key share one entry in `nuxtApp._asyncData`, so `data`, `error` and `status` stay in sync. It also:
- lets the key be a ref or getter;
- counts how many callers use each entry (`_deps`) and unhooks an entry when its last user unmounts or changes key;
- adds an `experimental.granularCachedData` flag and passes a `cause` to `getCachedData`;
- adds the request body to the `useFetch` auto-key;
- updates the docs and tests.

No blast-radius list is needed: the PR does not touch money numbers or access control. I did not run the test suite.

## Findings
- **[Blocker]** `packages/nuxt/src/app/composables/asyncData.ts:317-323` `[general/wrong-result]`: When `_deps` drops to 0, `unregister` calls `data._off()`, which removes the `app:data:refresh` hook. It never deletes `nuxtApp._asyncData[key]`, and `clearNuxtDataByKey` (`asyncData.ts:544-558`) only resets values. When a component with the same key mounts again, `nuxtApp._asyncData[key.value] ??= createAsyncData(...)` (`:276`) reuses the unhooked entry and only increments `_deps`. Concrete case: a page calls `useAsyncData('x', …)`, the user navigates away and back, then `refreshNuxtData('x')` or `refreshNuxtData()` runs. The hook is gone, so nothing refetches and the UI keeps old data with no error. The entry also stays in memory, so the "cleaned up" claim in the description does not hold.
  Fix: when `_deps` reaches 0, also `delete nuxtApp._asyncData[key]` (and its pending promise). Alternatively, register the hook again when a reused entry's `_deps` goes from 0 to 1. Add a test for unmount → remount → `refreshNuxtData`.

- **[Blocker]** `packages/nuxt/src/app/composables/asyncData.ts:472` (with `:281` and `:336`) `[general/wrong-result]`: `execute({ cause: 'initial' })` returns the `initialCachedData` captured when the entry was first created, not this caller's value. Before this PR, each call used its own `initialCachedData`. Concrete case: a page hydrates with key `x`, so the entry captures the payload value. The user navigates away, the entry survives (see the finding above), and the user navigates back. Line 275 computes a fresh (`undefined`) cached value, but the existing entry is reused. `initialFetch` then returns the old hydration value and skips the fetch, so the page shows stale data. The same happens when a second component mounts while the first is still mounted after a manual `refresh()`: `data` goes back to the hydration value.
  Fix: pass the caller's freshly computed cached data into `execute`, for example `execute({ cause: 'initial', cachedData })`, or have `execute` call `getCachedData(key, nuxtApp, { cause: 'initial' })` itself. Clear any captured value once it has been used.

- **[Blocker]** `packages/nuxt/src/app/composables/asyncData.ts:303` `[general/wrong-result]`: The `options.watch` callback captures `asyncData`, the entry for the key at setup time, so it always refreshes the original key's entry, never the current one. This breaks the common `useFetch(() => `/api/x/${id.value}`)` pattern, whose auto-key is a hash of the URL. Suppose `id` changes:
  1. The key watcher (default `pre` flush, `:327-337`) runs `execute` on the new key's entry. The `useFetch` handler creates abort controller #1 (`fetch.ts:152-154`).
  2. The `post`-flushed `options.watch` (`_request` is in its list, `fetch.ts:139`) runs `_execute` on the old entry.
  3. The same handler closure calls `controller.abort()`, so the new key's request rejects with an `AbortError`. The new entry ends up with `status: 'error'`.
  4. Meanwhile the old key's entry stores the response for the new URL.

  Fix: in the watch callback, look up the current entry with `nuxtApp._asyncData[key.value]!._execute(...)`. Skip it when the key watcher already ran `execute` in the same tick, for example by not watching key-derived sources a second time. Add a test that changes a reactive `useFetch` URL and checks the new data and status.

- **[Warning]** `test/basic.test.ts:2642`, `test/fixtures/basic/pages/useAsyncData/override.vue` (deleted): This deletes the only end-to-end test that a cancelled or overridden request does not overwrite `data` (`dedupe: 'cancel'`). It was not ported to the new `cause` option. This PR rewrote that exact path into `createAsyncData.execute`, so the behaviour is now untested.
  Fix: port the fixture, replacing `_initial: false` with `cause: 'refresh:manual'`, instead of deleting it.

- **[Nit]** `packages/nuxt/src/app/composables/asyncData.ts:139,405,414,440,475`: The code reads `asyncDataDefaults.value` and `asyncDataDefaults.errorValue`, but `experimental.defaults.useAsyncData` (`packages/schema/src/config/experimental.ts:412-414`) only defines `deep`. Both are always `undefined`, so this is dead configuration surface.
  Fix: add both to the schema with their defaults and docs, or use `undefined` directly.

- **[Nit]** `packages/nuxt/src/app/composables/asyncData.ts:114-117`: The key is checked to be a string only once, at setup. If a reactive key later resolves to a non-string, it gets through without the `TypeError` and becomes the `nuxtApp._asyncData` key.
  Fix: check the type inside the key watcher as well, or warn in dev.

VERDICT: REQUEST CHANGES

---

## PR 3, run 2

[Pull request #3](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/3): Use a single synced asyncData instance per key. Model: claude-opus-5-5.

## Summary

The PR makes every `useAsyncData`/`useFetch` call that uses the same key share one entry in `nuxtApp._asyncData`. It also:

- adds reference counting (`_deps`) and an unregister step for when the last user unmounts or changes key;
- accepts reactive keys (a ref, computed or getter);
- passes a `cause` to `getCachedData`;
- adds the `experimental.granularCachedData` flag;
- adds `body` to the automatic `useFetch` key;
- adds a dev warning when calls with the same key use different options;
- updates the docs and tests.

No blast-radius list is needed: REVIEW.md asks for one only when money numbers or access checks change, and this PR touches neither.

## Findings

- **[Blocker]** `packages/nuxt/src/app/composables/asyncData.ts:332`: [general/wrong-result] The `options.watch` watcher calls `asyncData._execute`. `asyncData` is the entry captured for the key at setup time (line 276), not the entry for the current `key.value`. Once a reactive key changes, watch-triggered refreshes run the handler on the old key's entry, which was already unregistered and possibly purged. The entry on screen never refreshes. `useFetch` is hit hardest: its key is computed from the request and query (`fetch.ts:100`), and its watch sources are those same values (`_fetchOptions`, `_request`). So one query change does two things. First the key watcher (default `pre` flush, line 353) starts a fetch on the new entry. Then the `post` watcher runs the old entry's handler, and `fetch.ts:182` calls `controller.abort()` on the new entry's request. That request rejects with an AbortError, and the `.catch` at line ~620 sets `error`/`status: 'error'` on the data the user sees. The result is a double request, and the visible data ends in an error state after an ordinary reactive query change.
  Fix: resolve the entry each time, for example `watch(options.watch, () => nuxtApp._asyncData[key.value]?._execute(...))`. In `useFetch`, stop putting watch sources that already change the key into `watch`, or skip the watch refresh when the key changed in the same tick. Add a test that changes a reactive `query` on `useFetch` and asserts one request and `status === 'success'`.

- **[Blocker]** `packages/nuxt/src/app/composables/asyncData.ts:343`: [general/wrong-result] When `_deps` reaches 0, the entry calls `_off()` but stays in `nuxtApp._asyncData`. The next component that uses the key reuses it through `??=` (line 276 and line 358), and two problems follow:
  1. The `app:data:refresh` hook was unregistered and is never added back. After navigating away and back, `refreshNuxtData('key')` and `refreshNuxtData()` silently skip that key.
  2. `execute({ cause: 'initial' })` (line ~613) returns the `initialCachedData` captured in the closure when the entry was first created. For a page that was hydrated from the payload, that means after leaving the page and coming back, `initialFetch()` (line 327) writes the old hydration value back into `data` and never fetches. Before this PR, `getCachedData` was evaluated per call, so the data was refetched.

  This contradicts the new docs ("Nuxt will remove that data") and the PR's stated cleanup.
  Fix: in `unregister`, when `_deps === 0`, delete the entry (`delete nuxtApp._asyncData[key]`, or set it to `undefined`) after `_off()` and the purge, so the next use builds a fresh entry with a fresh hook and fresh cached data. Alternatively, have the `'initial'` path call `options.getCachedData(key, nuxtApp, { cause: 'initial' })` again instead of using the closure value. Add a test for mount → unmount → remount → `refreshNuxtData`.

- **[Warning]** `test/fixtures/basic/pages/useAsyncData/override.vue` (deleted) and `test/basic.test.ts:2642`: The only end-to-end test that a cancelled or overridden request does not overwrite data is deleted rather than ported to the new `cause` API. This PR rewrites exactly that cancellation logic (`createAsyncData`'s `.cancelled` handling), so the behaviour is now untested.
  Fix: keep the fixture, replacing `_initial: false` with the default `cause`, and keep the test.

- **[Nit]** `packages/nuxt/src/app/composables/asyncData.ts:357-358`: The `if (!nuxtApp._asyncData[key])` guard followed by `??=` is redundant.
  Fix: drop the `if`.

- **[Nit]** `nuxt.config.ts:24-35`: The repo-level Vite plugin swaps `import.meta.dev /* and in test */` for `true` by matching a source comment, which is brittle: reformatting or minification breaks it without warning.
  Fix: use a named define such as `import.meta.test`, or set the flag through Vitest's `define`.

VERDICT: REQUEST CHANGES

---

## PR 4, run 1

[Pull request #4](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/4): Add a `handleCors` helper to `nuxt/server`. Model: claude-opus-5-5.

## Summary

This PR adds `handleCors(event, options)` to the portable `nuxt/server` surface. The shipped version is in `packages/nuxt/src/server/cors.ts`. The Nitro runtime re-exports h3's own `handleCors` from `nitro/h3` (`packages/nitro-server/src/runtime/server.ts:28`). On a preflight the helper sets the CORS headers on `event.res` and returns a `Response` with status 204, or the configured status. On any other request it sets the origin, credentials and expose headers and returns `false`. The PR also adds unit tests, parity tests against h3, an end-to-end preflight test, and a call in the `portable-extras/[id].ts` fixture.

No blast-radius list is needed. The change does not touch money values, organization data, data writes or secrets. It is a CORS helper that apps choose to call, its defaults are permissive and documented, and it does not change any access check.

I checked these cases in the shipped implementation. Each one behaves correctly:
- A refused origin gets only `vary: origin` and no `access-control-allow-origin`.
- A preflight without `Origin` or `Access-Control-Request-Method` is treated as an ordinary request.
- With `credentials` set, methods and headers given as `*` are replaced by the values the request asked for.
- When several parts add a `vary` value, the values are merged into one header.

## Findings

- **[Warning]** `packages/nitro-server/test/server.test.ts:172`: The parity test calls the shipped version as `handleCors(fallback, options)`, but calls h3 as `h3.handleCors(h3Event, options ?? {})`. Under the Nitro builder, `handleCors` from `nuxt/server` is h3's function. The public type says `options` is optional (`packages/nuxt/src/server/cors.ts:131`, and `FourXSurface` in `server-parity.test.ts:61`). The workaround suggests h3 needs the argument. If so, the documented call `handleCors(event)` may throw or behave differently under Nitro, and this test is written so it cannot catch that. I could not read h3's source here, so this is plausible rather than shown.
  Fix: Call `h3.handleCors(h3Event, options)` with no default, as the shipped side does. If h3 really needs the argument, wrap it in `server.ts` (`(event, options = {}) => h3HandleCors(event, options)`) so both builders accept the call without options.
- **[Nit]** `docs/1.getting-started/18.upgrade.md:552`: The migration steps still say `handleCors` stays on `nitro/h3`. `docs/3.guide/6.going-further/5.server-imports.md:143-162` also still says it needs `toNuxtRequestEvent` and an import from `nitro/h3`. The same old pattern is the JSDoc example for `toNuxtRequestEvent` at `packages/nuxt/src/server/index.ts:78-85`. After this PR all three point users at the non-portable import.
  Fix: List `handleCors` in the surface section of the docs, take it out of the "needs `toNuxtRequestEvent`" lists, and change the JSDoc example to another helper such as `proxyRequest`.
- **[Nit]** `packages/nuxt/src/server/cors.ts:55`: `allowed.test(origin)` keeps state between calls when a pattern has the `g` or `y` flag. A module-level `/^https:\/\/nuxt\.com$/g` would then allow and refuse the same origin on alternate requests. The option's JSDoc warns about anchoring but not about flags.
  Fix: Reset `allowed.lastIndex = 0` before calling `test`, or say in the `origin` JSDoc that the `g` and `y` flags must not be used.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 4, run 2

[Pull request #4](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/4): Add a `handleCors` helper to `nuxt/server`. Model: claude-opus-5-5.

## Summary
The PR adds `handleCors(event, options)` to `nuxt/server` (`packages/nuxt/src/server/cors.ts`). The helper answers CORS preflight requests with a `Response` (204 by default) and sets the CORS headers on `event.res.headers`. For a normal request it sets origin, credentials and exposed-headers headers and returns `false`, so the handler carries on. On Nitro builds the name is re-exported from `nitro/h3` instead (`packages/nitro-server/src/runtime/server.ts:28`). The PR also adds unit tests, parity tests against h3, an export-surface entry and an end-to-end preflight test against the basic fixture.

No blast-radius list is needed. The change touches no money number and no org-scoped access check: it adds an opt-in response-header helper, and no existing handler calls it except the test fixture.

I could not read h3's own `handleCors` because `node_modules` is not installed in this checkout. So I could not confirm the parity cases myself, for example whether h3 also emits `vary: origin` for a refused origin or reflects the requested method under `credentials`. The parity test in `packages/nitro-server/test/server.test.ts:160-175` covers this, and CI will check it.

## Findings
- **[Warning]** `packages/nuxt/src/server/cors.ts:133-141`: The defaults are merged with `{ ...defaults, ...options }`, so a key passed explicitly as `undefined` replaces its default instead of falling back to it. For example, `handleCors(event, { methods: config.methods })` with an unset config value makes `methodsHeaders` return `{}` (line 70). A preflight then gets no `access-control-allow-methods`, and the browser blocks any non-simple method. This contradicts the documented `@default '*'` (lines 18-21). The same happens with `exposeHeaders: undefined`, which drops the `'*'` default. `allowHeaders` is not affected, and neither is `origin`, which `originHeaders` treats as `'*'`. Whether h3 has the same behaviour depends on code I could not read, so this is plausible rather than shown.
  Fix: merge only the keys that are defined, e.g. `Object.fromEntries(Object.entries(options).filter(([, v]) => v !== undefined))`, or use `defu`. Add a test with `{ methods: undefined }`.
- **[Nit]** `packages/nuxt/src/server/cors.ts:55`: `allowed.test(origin)` on a RegExp with the `g` or `y` flag keeps `lastIndex` between calls, so the same allowed origin is accepted and refused on alternate requests.
  Fix: reset `allowed.lastIndex = 0` before testing, or say in the `origin` JSDoc that patterns must not use the `g` or `y` flags.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 5, run 1

[Pull request #5](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/5): Align Nuxt's server error handler with Nitro's default handler. Model: claude-sonnet-5-5.

## Summary

This PR rewrites `packages/nuxt/src/core/runtime/nitro/handlers/error.ts` so it works with Nitro's default error handler. Nitro now handles logging, JSON responses and the 404 redirect. Nuxt only renders its error page for HTML requests. `isJsonRequest` moves to `utils/error.ts`. The PR also changes the eslint ignore glob and the `NuxtError` type, and updates the tests and bundle-size snapshots.

The blast-radius list isn't needed. The PR touches no money numbers or access control.

## Findings

- **[Blocker]** `packages/nuxt/src/core/runtime/nitro/handlers/error.ts:59` `[general/wrong-result]`: The handler now imports `../templates/error-dev` and `../templates/error-500`. No `templates/` directory exists under `runtime/nitro/`. The generator in `packages/ui-templates/lib/render.ts:204` still copies these files into `src/core/runtime/nitro/handlers`. When the Nuxt error page can't be fetched, which is the case this fallback exists for, the dynamic import fails. The error handler then throws and the user gets no error page. The build may also fail to resolve the import. The eslint ignore glob in this PR already points at `templates/error-*`, so the PR is only half moved.
  Fix: change `render.ts:204` to write into `runtime/nitro/templates`, or keep the imports as `./error-dev` and `./error-500` and revert the eslint glob change. Also check that the `.gitignore` and build config entries for the generated files match the new location.

- **[Warning]** `packages/nuxt/src/core/runtime/nitro/handlers/error.ts:55`: `if (event.handled) { return }` now runs only after the `fetch` to the error route. Before, it ran before the fetch. The `fetch` therefore runs for already-handled requests, and the handler sets headers and a status before the check. `setResponseHeaders(event, defaultRes.headers)` also runs earlier. This could produce duplicate or conflicting writes on a handled event. The old code also re-checked `event.handled` after `res.text()`, and that check is gone. A response could be sent while the handler awaits the body.
  Fix: check `event.handled` before the fetch and again after `await res.text()`, as the old code did.

- **[Warning]** `packages/nuxt/src/core/runtime/nitro/handlers/error.ts:32`: `delete defaultRes.headers['content-security-policy']` strips the CSP header from the error page for every HTML error. That is intended so the error page can run JS. It also applies in production, so any CSP the app set through Nitro's default handler is dropped on error pages. The `content-type` delete has the same effect on header key casing. The deletes match lowercase keys only.
  Fix: confirm that `defaultRes.headers` keys are always lowercase. Consider limiting the CSP removal to cases where Nitro's default handler added it, and document that choice.

- **[Warning]** `test/basic.test.ts:1166`: The expected `message` now differs between dev and production (`'Server Error'` in production). Production error pages and the `error.vue` payload therefore lose the original message for custom errors. That is a behaviour change visible to users and to `useError()`. The PR description doesn't mention it.
  Fix: confirm this is intended and note it in the PR description. If it isn't intended, preserve `error.message` for non-unhandled errors.

- **[Nit]** `packages/nuxt/src/core/runtime/nitro/handlers/error.ts:3`: The `import type { NuxtPayload } from '#app/nuxt'` path differs from the previous `nuxt/app`. The blank line after the h3 import is stray.
  Fix: keep the import style used elsewhere in the runtime, and drop the blank line.

VERDICT: REQUEST CHANGES

---

## PR 5, run 2

[Pull request #5](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/5): Align Nuxt's server error handler with Nitro's default handler. Model: claude-sonnet-5-5.

## Summary

The PR rewrites `packages/nuxt/src/core/runtime/nitro/handlers/error.ts`. It now calls Nitro's `defaultHandler` for logging, JSON bodies and the 404 redirect, and it renders the Nuxt error page only for HTML requests. `isJsonRequest` moves to `utils/error.ts`. It also adds `error?: true` to `NuxtError`, updates two tests and the bundle-size snapshots, and changes an eslint ignore path.

The PR changes no money numbers and no access control, so REVIEW.md's blast-radius list doesn't apply. The only caller of the error handler is Nitro, through `nitro.ts:248` and `nitro.ts:567`. Both paths are unchanged.

## Findings

- **[Blocker]** `packages/nuxt/src/core/runtime/nitro/handlers/error.ts:59`: The handler now imports `../templates/error-dev` and `../templates/error-500`. No `runtime/nitro/templates/` directory exists in the PR. The files are generated and copied by `packages/ui-templates/lib/render.ts:203-204`, which still writes them to `runtime/nitro/handlers/`. The PR doesn't touch `render.ts`. The fallback path runs whenever the Nuxt renderer fetch fails (`res` is null), so it hits exactly the case that most needs an error page. In that case the dynamic import fails at build or run time, the error handler itself throws, and the client gets a bare Nitro failure. [general/wrong-result]
  Fix: change the destination in `render.ts` to `src/core/runtime/nitro/templates`, and make sure the directory is created and git-ignored the same way the old generated files were. Or keep the imports at `./error-dev` and `./error-500` and revert the eslint ignore change. Also check that `eslint.config.mjs` still ignores the real location.

- **[Warning]** `packages/nuxt/src/core/runtime/nitro/handlers/error.ts:9-12`: For a JSON request, the handler returns undefined before calling `defaultHandler`. That is correct only if Nitro falls back to its own default handler when the custom one returns nothing. The code doesn't show this, and the PR description says JSON handling is delegated. The test snapshot expects `"error": true` and an absolute `url` on the 404 JSON response, so the output format changes for API consumers.
  Fix: confirm the fallback against the pinned Nitro version, and note the JSON shape change (`url` is now absolute, and `message` is `Server Error` in production for unhandled errors) in the PR or changelog.

- **[Warning]** `packages/nuxt/src/core/runtime/nitro/handlers/error.ts:21-25`: The code builds the redirect response only when `statusCode === 404 && defaultRes.status === 302`. The body is sent as JSON text, and the headers are copied without a content-type. The `defaultRes.headers` object is also mutated (`delete`) after a path that reads it, and `setResponseHeaders` is called before the `event.handled` check on line 55. A handler that has already written the response could end up with duplicate or conflicting headers.
  Fix: move the `event.handled` check up to right after `defaultHandler` returns, and set the redirect `content-type` explicitly.

- **[Nit]** `packages/nuxt/src/core/runtime/nitro/handlers/error.ts:2-5`: There is a stray blank line inside the import block, and the file mixes `#app/nuxt` and `nuxt/app` type import styles with the rest of the package.
  Fix: tidy the imports.

VERDICT: REQUEST CHANGES

---

## PR 6, run 1

[Pull request #6](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/6): Add an abortController option to useAsyncData. Model: claude-opus-5-5.

## Summary

This PR passes an `AbortSignal` to `useAsyncData`/`useFetch` handlers through a new handler shape, `(nuxtApp, { signal })`. It aborts the in-flight request when a newer request replaces it (dedupe `cancel`) or when `clear()` is called, adds a `timeout` option on `useAsyncData` and on each `execute`/`refresh` call, and lets callers pass their own `signal`. `useFetch` drops its own AbortController and timeout workaround and uses the signal from asyncData instead. The PR also removes the old `cancelled` flag, which made a replaced promise resolve to the latest request.

The change doesn't move a money number or change access, so REVIEW.md does not require a blast-radius list. These callers do depend on the changed promise lifecycle in `execute`, and the findings below refer to them:
- `asyncReturn.refresh` / `execute`, at `asyncData.ts:405-412`
- server initial fetch, `onServerPrefetch(() => promise)` and the `app:created` hook, at `asyncData.ts:277-284`
- the `app:data:refresh` hook (`refreshNuxtData`), at `asyncData.ts:664-668`
- the params watcher `_execute({ cause: 'watch' })` and the key watcher's `wasRunning` check, at `asyncData.ts:342-385`
- the direct-await promise, at `asyncData.ts:426`
- `useFetch`, at `fetch.ts:150`

## Findings

- **[Blocker]** `packages/nuxt/src/app/composables/asyncData.ts:768-774` [general/wrong-result]: The old `if ((promise as any).cancelled) return` guard in `.finally` was removed, so the finally block of a cancelled request now runs. With the default `dedupe: 'cancel'`, a second `execute()` aborts the first request. The first promise then rejects, its `.catch` returns early, and its `.finally` runs `delete nuxtApp._asyncDataPromises[key]`. That deletes the newer request's promise while the newer request is still running. It also sets `pending.value = false` while that request is still in flight.
  This causes three wrong results:
  - A third `execute({ dedupe: 'defer' })` sees no running promise and starts a duplicate request instead of waiting for the current one.
  - The key watcher's `wasRunning` check (`:345`) reports that nothing is running.
  - The newest request's `.catch` guard at `:751` is skipped because the map entry is now `undefined`.

  Fix: in `.finally`, only clear state when this promise is still the current one: `if (nuxtApp._asyncDataPromises[key] === promise) { pending = false; delete … }`.

- **[Blocker]** `packages/nuxt/src/app/composables/asyncData.ts:749-752` [general/wrong-result]: A request replaced by dedupe now resolves to `undefined` straight away. Before this change, `.then`/`.catch` returned `nuxtApp._asyncDataPromises[key]`, so it resolved with the latest request. Two concrete cases go wrong:
  1. `await refresh(); use(data.value)` while a new request replaces the awaited one. The `await` resumes before any data has arrived.
  2. Two components on the server use the same key. The second `initialFetch` (`:278`) aborts the first one, so the first component's `onServerPrefetch(() => promise)` (`:280`) resolves early. That component renders with default or empty data, which can mean a hydration mismatch or a refetch on the client.

  Fix: in the "replaced" branch (and the internal-abort branch at `:755`), return `nuxtApp._asyncDataPromises[key]` again so the caller waits for the latest request.

- **[Blocker]** `packages/nuxt/src/app/composables/asyncData.ts:759-763` [general/swallowed-error]: Any `DOMException` named `AbortError` is treated as "aborted by the user". The code sets `status` to `'idle'` and returns without setting `error`. This also catches abort errors that come from the handler's own work, not from the signal asyncData passed in.
  Example: a handler runs `fetch(url, { signal: ownController.signal })` with its own timeout. Native `fetch` rejects with an `AbortError`, and now the caller sees `status: 'idle'` and `error: undefined`, so the failure disappears. The same code used to report `status: 'error'`.

  Fix: only treat the error as a user abort when `opts.signal?.aborted` is true and `error === opts.signal.reason`. Otherwise fall through to the normal error path.

- **[Warning]** `packages/nuxt/src/app/composables/fetch.ts:38`, `fetch.ts:112`: `timeout` is removed from `ComputedFetchOptions`, so `useFetch` no longer accepts a ref or getter for it. Before this PR, `toValue(opts.timeout)` made that work. A caller passing `timeout: ref(5000)` now gets a type error. If the type error is bypassed, `mergeAbortSignals` (`asyncData.ts:826`) only accepts a number, so the timeout is silently ignored and the request can hang with no timeout. This breaking change isn't mentioned in the docs changes.
  Fix: keep `MaybeRefOrGetter<number>` for `useFetch`, and pass `toValue(timeout)` per call through `execute` or the handler. Alternatively, document the breaking change.

- **[Warning]** `packages/nuxt/src/app/composables/asyncData.ts:652-660`: During prerender, the shared cache stores a single promise per key across page requests, but that promise was created with the first request's `signal`. If the first request is aborted (by dedupe, `clear()` or a timeout), the cached promise rejects. Every other prerendered page that reads that key then gets the abort, and the shared cache keeps the rejected promise. This is plausible from the code but not shown here.
  Fix: don't pass the per-request signal into the shared-cache handler, or remove the cache entry when the promise rejects.

- **[Nit]** `packages/nuxt/src/app/composables/asyncData.ts:861-863`: The fallback merge for runtimes without `AbortSignal.any` adds an `abort` listener to each input signal and never removes it. A long-lived signal that a caller passes into many `refresh` calls keeps every merged controller alive. In the same file, `asyncData._abortController` is kept after the request succeeds, and the next `execute` aborts it pointlessly.
  Fix: remove the listeners after the first abort or once the request settles, and set `_abortController = undefined` in `.finally` when it belongs to the current request.

VERDICT: REQUEST CHANGES

---

## PR 6, run 2

[Pull request #6](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/6): Add an abortController option to useAsyncData. Model: claude-opus-5-5.

## Summary

This PR passes an `AbortSignal` to `useAsyncData`/`useFetch` handlers as `handler(nuxtApp, { signal })`. It aborts a request that is still running when a newer request replaces it (dedupe `cancel`) or when `clear()` is called, and adds a `timeout` option. Callers can also pass their own `signal` and `timeout` to `refresh`/`execute`. `useFetch` no longer manages its own `AbortController` or timeout and relies on the one in `useAsyncData` instead. The old `cancelled` flag on promises is removed.

No blast-radius list is needed: the change moves no money number and changes no access check. The finding about a cancelled request applies to every `useAsyncData`/`useFetch`/`useLazy*` caller that refreshes while a request is still running, which includes watch-triggered refreshes and the `app:data:refresh` hook.

## Findings

- **[Blocker]** `packages/nuxt/src/app/composables/asyncData.ts:774`: `[general/wrong-result]` The `.finally` no longer skips cancelled promises (the `if ((promise as any).cancelled) return` guard was removed). A concrete sequence: `execute()` starts promise P1, then a second `execute()` (dedupe `cancel`) aborts P1 and stores P2 in `_asyncDataPromises[key]`. P1's `.catch` returns early, but P1's `.finally` still runs. It deletes `_asyncDataPromises[key]`, which now holds P2, and with the v3 `pendingWhenIdle` compat it also sets `pending` to `false` while P2 is still running. After that:
  - a third `execute({ dedupe: 'defer' })` finds no running promise and sends a duplicate request;
  - `await useAsyncData(...)` (line 427) and the key-change check `wasRunning` (line 345) can't see the request that is running;
  - `pending` shows `false` while a request is still running.

  The same thing happens after `clear()` followed by `refresh()` before the abort's microtask runs.
  Fix: in `.finally`, only clean up when the entry still points at this promise: `if (nuxtApp._asyncDataPromises[key] === promise) { pending = false; delete ... }`.

- **[Blocker]** `packages/nuxt/src/app/composables/asyncData.ts:750`: `[general/wrong-result]` Before this PR, a cancelled request's promise resolved to the newest request's promise (`return nuxtApp._asyncDataPromises[key]`). Now the cancelled promise's `.catch` returns `undefined`, so it settles as soon as it is aborted. Example: two quick `refresh()` calls (or a watch-triggered refresh followed by a manual one). `await` on the first resolves straight away, before the newer request has written `data`, so the caller reads stale `data.value`/`status`. This breaks the contract that `await refresh()` means the data is up to date.
  Fix: in the replaced-promise branch, keep the old behaviour with `return nuxtApp._asyncDataPromises[key]`, as the removed code did.

- **[Warning]** `packages/nuxt/src/app/composables/asyncData.ts:760`: Any `DOMException` with name `AbortError` now sets status to `idle` with no `error` and leaves `data` unchanged. That includes errors thrown by the handler itself, such as a native `fetch` aborted by the handler's own controller. Callers that relied on `error`/`status === 'error'` lose that error without notice. Behaviour also depends on the type of the abort reason: `controller.abort('x')` gives `idle`, `controller.abort(new Error('x'))` gives `error` (the test at `test/nuxt/use-async-data.test.ts` "should merge multiple abort signals" depends on this).
  Fix: decide "aborted by the caller" from `opts.signal?.aborted` (and from the internal controller), not from the type of the error object, and treat every other `AbortError` as an error.

- **[Warning]** `packages/nuxt/src/app/composables/fetch.ts:112`: `timeout` used to be read with `toValue(opts.timeout)` (a `MaybeRefOrGetter`). Now it is passed through unchanged, and `mergeAbortSignals` ignores anything that is not `typeof 'number'`. A JS caller, or one using an `as any` cast, who passes a ref or getter now gets no timeout and no warning. The type also narrows quietly from `MaybeRefOrGetter<number>` to `number`, which is a breaking change for TS users.
  Fix: call `toValue(timeout)` inside the handler/execute path, or keep accepting `MaybeRefOrGetter<number>` and unwrap it at line 709.

- **[Warning]** `packages/nuxt/src/app/composables/asyncData.ts:659`: When prerendering, `_sharedPrerenderCache` stores one promise per key and shares it across pages. That promise now holds the first request's `signal`. If that request is aborted, or hits a `timeout`, the cached promise rejects and every later page that uses the same key gets that rejection.
  Fix: don't pass the per-request signal into the shared handler call, or remove the cache entry when the promise rejects.

- **[Warning]** `packages/nuxt/src/app/composables/asyncData.ts:413`: Only the `clear()` returned by the composable aborts a request that is still running. The global `clearNuxtData()` (line 592) and the purge in `_off` still call `clearNuxtDataByKey` directly. Those requests are no longer aborted and now finish with no cancellation guard, which is the same pattern as the `.finally` finding above.
  Fix: move the abort into `clearNuxtDataByKey` so all three paths abort.

- **[Nit]** `packages/nuxt/src/app/composables/asyncData.ts:756`: `asyncData._abortController?.signal.aborted` is effectively never true when it is checked. Dedupe replaces the controller with a fresh one, and `clear()` sets it to `undefined`, so this branch is dead code with a misleading comment.
  Fix: remove it, or keep a reference to the controller each request was started with and check that one.

VERDICT: REQUEST CHANGES

---

## PR 7, run 1

[Pull request #7](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/7): Move dev-server CORS handling into the Nitro builder. Model: claude-opus-5-5.

## Summary

This PR moves dev-server CORS handling out of the builders and into Nitro. The Vite, webpack and rspack dev handlers no longer call `handleCors`. Instead, the `server:devHandler` hook gets a second argument, `{ cors(path) }`, and Nitro's listener (`packages/nitro-server/src/index.ts:864`) wraps the builder handler and applies `nuxt.options.devServer.cors` plus `Vary: Origin` when `cors(path)` returns true.

- **Vite:** the old `isViteRoute` test that gated CORS is copied into the `cors` callback, so it still respects `useViteCors`, the base path, middleware routes and proxy paths. `defineLazyEventHandler` is replaced by a lazily cached `isProxyPath`.
- **Webpack and rspack:** the handlers pass `cors: () => true`, which keeps the old CORS-on-every-path behaviour. `fromNodeMiddleware` is replaced by calling the Node middleware directly.
- **h3 dependency:** all `createError` calls in the builders are now thrown plain objects, and the builders only import h3 types from both h3 v1 and h3 v2 (`h3-next`). h3 moves to devDependencies in vite, webpack and rspack.

The CORS logic itself matches the old behaviour. The problems are in the public hook contract and in error handling that changed along the way.

**Blast radius:** the PR touches no money values or access control, so REVIEW.md's blast-radius list does not apply. For reference, the hook's callers and listeners in this repo:
- `packages/vite/src/plugins/dev-server.ts:190` calls `server:devHandler` with a `cors` callback.
- `packages/webpack/src/webpack.ts:125` calls `server:devHandler` with `cors: () => true`. rspack re-exports this file.
- `packages/nitro-server/src/index.ts:864` is the only listener.
- `docs/4.api/6.advanced/1.hooks.md:58` documents the hook, and is not updated.

## Findings

- **[Warning]** `packages/nitro-server/src/index.ts:866`: `server:devHandler` is a documented public hook (`docs/4.api/6.advanced/1.hooks.md:58`), and the listener now assumes it always gets a second `options` argument. A module or custom builder that still calls `nuxt.callHook('server:devHandler', handler)` with one argument will throw `TypeError: Cannot read properties of undefined (reading 'cors')` on every dev request. Before this change the same call worked. The failing callers would be in other repos, so I can't show it from this one, but it is a breaking change to a public API.
  Fix: default the argument, for example `(h, options = { cors: () => true })` (or `() => false` to keep CORS off), and mark the new second parameter optional in `augments.ts`.

- **[Warning]** `packages/vite/src/plugins/dev-server.ts:185`: the old guard `const ended = event.node.res.writableEnded || event.handled; if (!ended && …)` was removed. Now, whenever the Vite middleware chain calls `next()` after a middleware has already written the response (a user or plugin middleware that does `res.end()` and then `next()`), the handler still throws a 404 for any `buildAssetsDir` path that is outside `staticBases` and `devHandlerRegexes`. That path then fails with `ERR_HTTP_HEADERS_SENT` or a logged error instead of the response that was already sent.
  Fix: put the ended check back, using the `res` you already destructured: `if (!res.writableEnded && url.startsWith(...) && ...)`.

- **[Warning]** `packages/vite/src/plugins/dev-server.ts:186` (same pattern at `packages/webpack/src/webpack.ts:143`, `packages/vite/src/vite-node-entry.ts:54` and `:63`, and `packages/vite/src/plugins/vite-node.ts:277/288/314/321`): replacing `createError(...)` with a thrown plain object changes how h3 v1 treats the error. h3 v1's app error path calls `createError(_error)` and sets `unhandled = true` when the thrown value is not an H3Error. Nitro's dev error handler then logs these as unhandled request errors. As a result, every expected 404 for a missing `/_nuxt/` asset, and the webpack 403 for cross-site no-cors requests, is now logged as an unhandled server error. Vite transform errors also stop being `Error` instances (no `instanceof Error`, no prototype stack handling).
  Fix: throw a real error that carries the status, for example `Object.assign(new Error('Not Found'), { status: 404, statusCode: 404 })`, or a small local `createHttpError` helper used in all of these places. Then both h3 versions treat it as an intended HTTP error.

- **[Nit]** `docs/4.api/6.advanced/1.hooks.md:58`: the hooks table still lists only `handler` for `server:devHandler`.
  Fix: document the new `options: { cors(path) }` argument.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 7, run 2

[Pull request #7](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/7): Move dev-server CORS handling into the Nitro builder. Model: claude-opus-5-5.

## Summary
The PR moves `devServer.cors` handling out of the Vite and webpack/rspack dev middleware and into the Nitro dev server. The `server:devHandler` hook gets a second argument, `options.cors(path)`, and the Nitro wrapper uses it to decide whether to run `handleCors` and set `Vary: Origin` (`packages/nitro-server/src/index.ts:864-875`). The builders now import h3 only as types: `h3` moves to devDependencies, and an `h3-next` (v2) alias is added. Each builder has a local `defineEventHandler` shim, and it now throws plain error objects instead of calling `createError`. Node req/res come from `event.node` (v1) or `event.runtime.node` (v2).

Blast radius: no money numbers or org/data access are touched. CORS here only applies to the dev server. Callers of the changed hook in this repo:
- `packages/vite/src/plugins/dev-server.ts:190`: updated, passes a `cors` predicate equivalent to the old `isViteRoute && !useViteCors` logic.
- `packages/webpack/src/webpack.ts:125` (rspack uses this too): updated, passes `cors: () => true`, matching the old behaviour of applying CORS to every request.
- Consumer: `packages/nitro-server/src/index.ts:864`.
- Docs: `docs/4.api/6.advanced/1.hooks.md:58` still documents only `handler`.

## Findings
- **[Warning]** `packages/webpack/src/webpack.ts:132`: The old code ran `webpack-hot-middleware` through `fromNodeMiddleware`. h3's `callNodeListener` also settles that promise when the response emits `close`/`error`. The new hand-written `new Promise(... hotMiddleware(req, res, next))` settles only when `next` is called. On the HMR event-stream path (`/__webpack_hmr/<name>`) the hot middleware keeps the response open and never calls `next`. So every HMR connection, including each reconnect after a page reload, leaves a handler promise that never settles. That leaks memory over a long dev session. It is plausible rather than shown because the `next` behaviour lives in `webpack-hot-middleware`, which I could not read here.
  Fix: also settle on `res.once('close', ...)` and `res.once('error', ...)`, the way h3 does, or keep `fromNodeMiddleware` behind a v1/v2 check.
- **[Warning]** `packages/vite/src/plugins/dev-server.ts:186`: The old guard `const ended = event.node.res.writableEnded || event.handled; if (!ended && ...)` was removed. Now a `buildAssetsDir` request that a Vite middleware has already answered, but that still calls `next()`, throws `{ status: 404 }` after the response was written. That gives "headers already sent" errors or a broken response where it used to be a no-op.
  Fix: put the check back, e.g. `if (!res.writableEnded && url.startsWith(...))`. `res` is already available from `event.node` / `event.runtime.node`.
- **[Warning]** `packages/nitro-server/src/index.ts:866`: `server:devHandler` is a public, documented hook. The new consumer calls `options.cors(event.path)` without a guard. Any module or custom builder outside this repo that still calls `callHook('server:devHandler', handler)` with one argument will now throw `TypeError: Cannot read properties of undefined` on every dev request, and the dev server breaks. The type in `augments.ts:76` also makes `options` required, so this is a breaking hook-signature change. The PR description doesn't call it out.
  Fix: make it optional (`options?: { cors?: (path: string) => boolean }`) and default to the old safe behaviour, e.g. `if (options?.cors?.(event.path) ?? false)` or `?? true`. Pick one and document it.
- **[Nit]** `docs/4.api/6.advanced/1.hooks.md:58`: The hook table still lists only `handler` for `server:devHandler`.
  Fix: add the `options: { cors }` argument to the docs.
- **[Nit]** `packages/vite/src/plugins/vite-node.ts:277`: The plain objects now thrown (and the same pattern at lines 288, 314 and 321) have no `stack`. So `sendError` sends `stack: undefined`, and `packages/vite/src/vite-node.ts:148` overwrites the client error's stack with `undefined`. That removes debugging context that `createError` used to supply.
  Fix: throw `Object.assign(new Error(msg), { status })`, or make `vite-node.ts:148` keep the local stack when `response.error.stack` is missing.
- **[Nit]** `packages/vite/package.json:31`: The new `h3`/`h3-next` devDependencies use caret ranges here but exact pins in `packages/webpack/package.json` and `packages/rspack/package.json`.
  Fix: use the same specifiers in all three packages.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 8, run 1

[Pull request #8](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/8): Move the Nuxt renderer to a fetch-style handler. Model: claude-opus-5-5.

## Summary

This PR turns the Nuxt page renderer (`renderer.ts`) and the island renderer (`island.ts`) from h3 `defineEventHandler` handlers into `{ fetch(request) }` handlers that return `Response` objects. Each handler builds its own `H3Event` from the request. `~renderResponse` becomes a real `Response`. The old `returnResponse`/`returnIslandResponse` are replaced by `returnRenderResponse` and `rethrowWithResponseHeaders`, both in `utils/renderer/app.ts`, and `RenderResponse` is replaced by a local `CachedResponse` type. Island requests are no longer registered as their own server handler (`/__nuxt_island/**`). The page renderer now passes them on to the island renderer itself.

No money numbers or access checks change, so REVIEW.md's blast-radius list does not apply. For reference, the changed handlers are reached from:
- `packages/nitro-server/src/index.ts:170` and `:875`: the renderer handler registration.
- `packages/nitro-server/src/runtime/handlers/error.ts:58`: an internal `serverFetch('/__nuxt_error')`, which reads `error.headers` and merges them at `:16`.
- `~renderResponse` is written in `composables/router.ts:220` and `pages/runtime/plugins/router.ts:290`.

I couldn't check how Nitro/h3 v2 call a `{ fetch }` renderer because `node_modules` is not installed. The findings below rely only on the code in this repo.

## Findings

- **[Blocker]** `packages/nitro-server/src/runtime/handlers/renderer.ts:244`: [general/data-loss] Headers set during render are dropped from `_payload.json` responses. The handler now creates its own `H3Event` (`renderer.ts:~67`), so anything written to `event.res.headers` only reaches the client if it is passed into the returned `Response`. The HTML path passes `event.res` and the redirect path merges it through `returnRenderResponse`. The payload path builds `new FastResponse(response.body, response)` from `renderPayloadResponse`, which only has `content-type` and `x-powered-by` (`payload.ts:17-20`). The old `returnResponse` wrote those headers onto `event.res`, so they used to be sent along with it.
  Example: an ISR/`cache` route with runtime payload extraction where a page writes `useCookie(...)` or calls `setResponseHeader`. The `Set-Cookie` and custom headers are on the HTML response but silently missing from the `_payload.json` response for the same route. The prerender cache-hit branch at `renderer.ts:148-150` has the same problem, and its `event.res.headers.set('content-type', ...)` at `:148` is now dead code.
  Fix: in both places return `returnRenderResponse`-style output that merges `event.res.headers` with the cached or payload headers, e.g. `new FastResponse(response.body, { status, statusText, headers: mergeHeaders(new Headers(event.res.headers), new Headers(response.headers)) })`. Add a test like the new redirect one, but for `_payload.json`.

- **[Blocker]** `packages/nitro-server/src/runtime/utils/renderer/app.ts:70`: `rethrowWithResponseHeaders` changes the thrown error in place by appending this request's `set-cookie` headers to `error.headers`.
  - If the same error object is thrown on more than one request, cookies leak between users. An example is a module-scope `const NotFound = createError({ status: 404 })` that a page or middleware throws.
  - Request B's error response, which `error.ts:16` builds from `error.headers`, would then carry request A's `Set-Cookie`, possibly a session cookie, and the list keeps growing.

  This can expose one user's data to another, so REVIEW.md makes it a Blocker even though it depends on how app code creates its errors. It would only be safe if every error reaching this function is created fresh for the request, and nothing in this repo guarantees that.
  Problem pattern: separately, `error.headers = …` throws a `TypeError` in strict mode when the thrown value is a primitive or `null` (`throw 'x'`, `throw undefined`). That hides the original error.
  Fix: don't change the original error. Wrap it in a per-request error that carries the merged headers, for example `new HTTPError({ cause: error, status: error?.status, headers: merged, ... })`, or attach the headers to the event context for `error.ts` to read. Handle non-object throws too.

- **[Warning]** `packages/nitro-server/src/runtime/handlers/island.ts:66`: island `~renderResponse` values with status ≥ 400 are no longer thrown as `HTTPError`. Example: the "Invalid island request path" 400 from `pages/runtime/plugins/router.ts:290`. They are now returned straight away as an empty-body `Response`, with the `content-type: application/json` header set at `island.ts:~31`.
  As a result, Nitro's error handler and `error` hooks never run, so no JSON error body is returned and the error is not logged. This changes what island clients and monitoring see.
  Fix: keep the old behaviour. When `response.status >= 400`, throw `new HTTPError({ status, statusText })` before calling `returnRenderResponse`.

- **[Warning]** `packages/nitro-server/src/index.ts:108`: the `/__nuxt_island/**` server handler registration is removed, and island requests are now sent on from inside the catch-all renderer (`renderer.ts:~70`). Before, the dedicated route beat user server routes. Now any user catch-all server route, such as `server/routes/[...].ts` (a common proxy pattern), or a more specific Nitro route will handle `/__nuxt_island/*` before the renderer sees it. Server components then break with no error. This is likely but not shown, because it depends on Nitro's route order.
  Fix: keep registering a `/__nuxt_island/**` server handler that points at the island fetch handler, or document and test that islands still take priority over user catch-all routes.

- **[Nit]** `packages/nitro-server/src/runtime/utils/renderer/app.ts:68`: `// TODO: rethink this before nuxt v5` sits on a new public helper with no linked issue or explanation of what needs rethinking.
  Fix: add a short note or an issue link.

VERDICT: REQUEST CHANGES

---

## PR 8, run 2

[Pull request #8](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/8): Move the Nuxt renderer to a fetch-style handler. Model: claude-opus-5-5.

## Summary
This PR changes the page renderer (`renderer.ts`) and the island renderer (`island.ts`) from h3 `defineEventHandler` handlers into `{ fetch(request) }` handlers. Each one builds its own `H3Event` and returns a `FastResponse`. `~renderResponse` is now a real `Response`. Two new helpers live in `utils/renderer/app.ts`: `returnRenderResponse` merges headers from the render into a redirect or reject response, and `rethrowWithResponseHeaders` puts them onto thrown errors. The island handler is no longer registered as its own `/__nuxt_island/**` server handler. The renderer now sends those requests on to it. The prerender caches now store objects (`CachedResponse` and `NuxtIslandResponse`) instead of nitro's `RenderResponse` or a string. A new test covers keeping a cookie on a redirect.

Blast radius: the PR changes no money numbers and no access checks, so REVIEW.md does not ask for the list.

I could not run anything: the worktree has no `node_modules`. I also could not check the h3 or nitro internals, so the findings below come only from the code in this repo.

## Findings
- **[Blocker]** `packages/nitro-server/src/runtime/handlers/renderer.ts:244`: `[general/data-loss]` The payload branch returns `new FastResponse(response.body, response)`. Its headers come only from `renderPayloadResponse`, which sets just `content-type` and `x-powered-by` (`payload.ts:17-20`). The handler now builds its own `H3Event` (`renderer.ts:66`), so nothing merges the per-request `event.res.headers` back in later. Headers written during the render are lost, including the `set-cookie` that `useCookie` writes in `app:rendered`, which runs before this line (`renderer.ts:226`). Before this PR, `returnResponse` wrote the headers onto `event.res`, and h3 sent them. Example: a page with a `cache` or `isr` route rule that sets a cookie or a response header. A request to its `/_payload.json` now gets neither. The prerender cache-hit branch has the same problem (`renderer.ts:147-149`): the `content-type` set on `event.res` there is never sent, and if `getItem` returns nothing, the code sends an empty 200.
  Fix: build both responses the way `returnRenderResponse` does, e.g. `new FastResponse(response.body, { status: response.status, statusText: response.statusText, headers: mergeHeaders(new Headers(event.res.headers), new Headers(response.headers)) })`. Add a test that requests `_payload.json` for a page that sets a cookie.
- **[Warning]** `packages/nitro-server/src/runtime/utils/renderer/app.ts:70`: `rethrowWithResponseHeaders` assigns `error.headers` without checking what `error` is. Pages and components can throw any value. If one throws a string, `renderToString` rejects with it, and `island.ts:131` re-throws the raw value, which then reaches this helper. On a primitive, the assignment throws a `TypeError` in strict ESM. On `null` or `undefined`, the read `error.headers` throws first. Either way, that new error replaces the original one in error handling and logs. Separately, `mergeHeaders(errorHeaders, event.res.headers)` lets headers from the render overwrite any header the error set itself (for example `cache-control` or `www-authenticate` on an `HTTPError`).
  Fix: only add headers when `error` is an object (`error && typeof error === 'object'`). Otherwise wrap the value in an `HTTPError` first. Reverse the merge order so the error's own headers win.
- **[Warning]** `packages/nitro-server/src/runtime/handlers/island.ts:65-67`: The old island code turned a `~renderResponse` with `status >= 400` into an `HTTPError`. This PR drops that check, so the response is returned as-is. The 400 "Invalid island request path" reject (`pages/runtime/plugins/router.ts:290`) now returns an empty body with `content-type: application/json` copied from `event.res`, instead of going through Nuxt's error handler. That changes behaviour for clients and for `app:error`/error-page handling, and no test covers it.
  Fix: keep the `>= 400` → `throw new HTTPError({ status, statusText, headers })` branch, or add a test that pins down the new behaviour on purpose.
- **[Nit]** `packages/nuxt/src/app/nuxt.ts:80`: `~renderResponse` changes from a plain object to a `Response`. It is marked `@internal`, but modules outside this repo that set it as `{ status, headers, body }` will now break at `response.headers` iteration in `mergeHeaders`.
  Fix: in `returnRenderResponse`, convert a plain object into a `Response`, or say in the changelog that this breaks.
- **[Nit]** `packages/nitro-server/src/runtime/handlers/renderer.ts:66-69`: The `H3Event` built for `/__nuxt_island/` requests is thrown away, because `island.ts` builds a second one from the same request.
  Fix: check `new URL(request.url).pathname` before creating the event.

VERDICT: REQUEST CHANGES

---

## PR 9, run 1

[Pull request #9](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/9): Add a `serialize` option to keep async data out of the payload. Model: claude-sonnet-5-5.

## Summary
This PR adds a `serialize` option to `useAsyncData` and `useFetch`. When `serialize` is `false`, resolved and cached data is not written to `nuxtApp.payload.data`, so it stays out of `__NUXT_DATA__`. The option is part of the key-mismatch hash, which gives a dev warning when calls sharing a key disagree on it.

A new experimental flag, `stripNeverHydratedData`, defaults `serialize` to `false` on the server. It applies to calls made inside `hydrate-never` lazy components. Those components provide `neverHydratedSymbol`, and `useAsyncData` injects it.

The change has no money, access-control, secret or data-write surface, and none of REVIEW.md's blocker classes apply, so no blast-radius list is needed. I read the diff and the surrounding `asyncData.ts` code but did not run the tests.

I checked these and found no problem:
- **Injection timing:** `inject` runs in the synchronous part of the call, inside `getCurrentInstance()`, so it is safe.
- **Client behaviour:** the flag only takes effect with `import.meta.server`, so the client is unchanged.
- **Default path:** with `serialize` unset or `true`, the payload writes behave as before.

## Findings
- **[Warning]** `packages/nuxt/src/app/composables/asyncData.ts:406`: Under the experimental flag, a key shared between a `hydrate-never` component and a normally hydrated one follows whichever call runs first on the server. If the never-hydrated call wins, the data is missing from the payload. The hydrating component then finds no payload data and refetches on the client, or mismatches. The doc comment and the dev warning both cover this. It is still a plausible silent regression for anyone who turns the flag on, and I could not confirm it from the code alone.
  Fix: add a test with a shared key covering both call orders, and state in the experimental docs that the flag is unsafe with shared keys. Alternatively, when a later call has `serialize !== false` on an existing entry, write its data into the payload.
- **[Nit]** `docs/4.api/2.composables/use-async-data.md:222` and `docs/4.api/2.composables/use-fetch.md:233`: The `v4.6` badge assumes the release version that will ship this.
  Fix: confirm the version at merge time.
- **[Nit]** `test/nuxt/use-async-data.test.ts:298`: No test covers the `stripNeverHydratedData` default or the `provide`/`inject` path through `createLazyNeverComponent`. It is also not tested that an explicit `serialize: true` overrides the flag.
  Fix: add a server-side test with the flag on, a `hydrate-never` wrapper, and both an explicit and an unset `serialize`.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 9, run 2

[Pull request #9](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/9): Add a `serialize` option to keep async data out of the payload. Model: claude-sonnet-5-5.

## Summary

This PR adds a `serialize` option to `useAsyncData` and `useFetch`. With `serialize: false`, resolved data and cached data are not written to `nuxtApp.payload.data`, so they stay out of `__NUXT_DATA__`. The option is also added to the dev-mode mismatch hash, which gives a NUXT_E3004 warning when calls sharing a key disagree on it.

A new experimental flag, `stripNeverHydratedData`, defaults `serialize` to `false` on the server for calls made inside `hydrate-never` lazy components. The lazy wrapper does this by providing `neverHydratedSymbol` through `provide`, and `useAsyncData` reads it with `inject`. The `inject` call is guarded by `getCurrentInstance()` and `import.meta.server`.

I found no money numbers, no organization scoping or access checks, no production writes and no secrets in this change. No blast-radius list is needed.

I read the flag logic in `asyncData.ts` and the surrounding `useAsyncData` flow. I did not run the tests.

## Findings

- **[Warning]** `packages/nuxt/src/app/composables/asyncData.ts:406`: The new flag path has no test. The new tests cover only the explicit `serialize: false` option. Nothing covers the `provide`/`inject` wiring from `createLazyNeverComponent`, the precedence of an explicit `serialize: true` over the flag, or the nested-child case. A regression there would silently put data back in the payload, or take it out of the payload for components that do hydrate.
  Fix: add a test with `stripNeverHydratedData` enabled. It should render a `hydrate-never` component that calls `useAsyncData` and assert the key is absent from the payload. It should also check that an explicit `serialize: true` still serializes and that a non-lazy component still serializes.

- **[Nit]** `packages/nuxt/src/app/composables/asyncData.ts:849`: Shared keys follow the options of whichever call creates the entry first, because `buildAsyncData` captures that call's `options`. If a never-hydrated component calls first and a hydrating component uses the same key, the data is omitted from the payload and the hydrating component refetches on the client. The docs and schema note this and the dev warning fires. A short note in the `useAsyncData` docs saying that key sharing breaks `serialize: false` would make the behavior easier to find. This is not a defect.
  Fix: optional doc line.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 10, run 1

[Pull request #10](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/10): Forward request headers with useRequestFetch. Model: claude-sonnet-5-5.

## Summary

This PR changes `useRequestFetch()` on the server. It now returns a per-request `$fetch` wrapper, cached in a `WeakMap` keyed by the H3 event. For string URLs that start with `/`, the wrapper copies the incoming request's headers onto the sub-request. It skips a deny-list of hop-by-hop headers and body or condition headers, and it never overrides headers the caller set explicitly. Server-side `useFetch` (`fetch.ts:371`) and `NuxtIsland` (`nuxt-island.ts:112`) now use this wrapper. The client path is unchanged. The PR adds tests and fixtures for `useFetch` and for island fetches.

I checked the following and found no problems:
- **Absolute URLs:** they are not forwarded, because the check is on the final string `ofetch` passes to `fetch`. A custom `baseURL` or island `source` that is absolute therefore never receives the cookie or authorization headers.
- **Cross-request leakage:** the per-event `WeakMap` cache means one request's headers cannot reach another's.
- **Context:** `useAsyncData` runs the handler inside `runWithContext` (`asyncData.ts:830`), so calling `useRequestFetch()` from the `useFetch` handler is safe.

This change does not move a money number, and no access check changes in a way the blast-radius rule covers. Credentials are forwarded only to local, same-origin routes.

## Findings

- **[Warning]** `packages/nuxt/src/app/composables/ssr.ts:50`: `UNFORWARDED_HEADERS` leaves out `range`, even though `if-range` is on the list. The PR description says headers describing the original request's conditions are not forwarded. A page request that carries `Range` (media or partial fetches, some crawlers and proxies) now passes it to every internal API call. A handler or static route that honours `Range` can then return a 206 with a truncated body, and SSR data would be wrong or broken. The same applies to browser metadata that describes the page navigation rather than the sub-request: `sec-fetch-dest`, `sec-fetch-mode`, `sec-fetch-site`, `sec-fetch-user`, `upgrade-insecure-requests`, `origin` and `referer`. `content-encoding` and `content-language` describe a request body and are also missing.
  Fix: add `range`, `content-encoding` and `content-language` to the set. Consider an allow-list or prefix filter (`sec-fetch-*`) instead of a deny-list.

- **[Warning]** `packages/nuxt/src/app/components/nuxt-island.ts:112`: island sub-requests on the server now carry the page's `cookie` and `authorization`. Before this change they carried neither. Island responses can be cached or prerendered by route rules or by the island hash. If an island is cached, user-specific output could be served to other users. I could not show that from the diff, because the test fixtures define no cache or route rules. The new tests only check that headers arrive, not that cached islands stay user-neutral.
  Fix: add a test with a cached or prerendered island plus differing cookies. Alternatively, document that forwarded credentials make island output per-user, and skip forwarding when the island is cacheable.

- **[Nit]** `packages/nuxt/src/app/composables/ssr.ts:77`: `request[0] === '/'` also matches protocol-relative URLs such as `//host/path`, so a user-controlled `//host` string would also receive the forwarded headers. Nitro's local fetch most likely treats it as a path, but I couldn't confirm that.
  Fix: use `request[0] === '/' && request[1] !== '/'`.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 10, run 2

[Pull request #10](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/10): Forward request headers with useRequestFetch. Model: claude-sonnet-5-5.

## Summary

This PR changes `useRequestFetch()` on the server so that relative-URL calls forward the incoming request's headers. It wraps `$fetch` per H3 event and caches the wrapper in a `WeakMap`. It skips a blocklist of hop-by-hop headers and body or condition headers. The same wrapper is now used by server-side `useFetch` (`fetch.ts:371`) and by `NuxtIsland` subrequests (`nuxt-island.ts:112,227`). Client behaviour is unchanged. The PR adds tests and fixtures for `useFetch` and for islands, and a 1k bump to the bundle-size snapshot.

I found no money, cross-organisation or production-write issue in the diff. The callers affected are `useFetch`/`useLazyFetch` (server), `NuxtIsland`, and any user code that calls `useRequestFetch()`. Absolute URLs and `fetchOptions.$fetch` overrides are not wrapped.

Credentials (`cookie`, `authorization`) now go to every relative call by default. That includes island and `useFetch` calls that were anonymous before. This is the intended behaviour, but it adds the risks below.

## Findings

- **[Warning]** `packages/nuxt/src/app/composables/ssr.ts:49`: The header filter is a blocklist, so new or unusual request headers are forwarded without anyone deciding to. `range` is not blocked, although `if-range` is. A client sending `Range` makes the internal API or island return 206 or partial content, which breaks the JSON parse. `origin`, `sec-fetch-*`, `cache-control`, `pragma` and `content-encoding` are also replayed. The PR description says conditions and body descriptors are excluded, and `range` is one of those.
  Fix: add `range` (and consider `content-encoding`, `content-language`, `cache-control`, `pragma`) to `UNFORWARDED_HEADERS`. A better option is to forward by allowlist, or to let users configure the list.

- **[Warning]** `packages/nuxt/src/app/composables/ssr.ts:73`: The check `request[0] === '/'` is also true for protocol-relative URLs such as `//other-host/x`. Such a URL is treated as a relative path, so `cookie` and `authorization` could be attached to it. It is not shown that Nitro's `$fetch` sends it off-host. It is also a path where the credentials are attached on a string-prefix test and not on a check that the target is local. This matters because `useFetch` URLs and island `source` values can be user-influenced.
  Fix: use `request[0] === '/' && request[1] !== '/'`, or parse the URL. Add a test for `//host/path`.

- **[Warning]** `packages/nuxt/src/app/composables/fetch.ts:371`: Server-side `useFetch` now sends the visitor's credentials to every relative URL. If a relative path is handled by a `routeRules` proxy or a proxy handler to an external origin, the visitor's `cookie` and `authorization` go to that third party. The new test only covers an internal API route.
  Fix: document this in the `useFetch` and `useRequestFetch` docs and in the migration notes. Consider an opt-out, such as `useFetch(..., { forwardHeaders: false })`, or skip proxied routes. Add a test for the proxy case.

- **[Nit]** `test/basic.test.ts:809`: The test parses the page HTML with a regex and replaces `&quot;` by hand, so any escaping change breaks it.
  Fix: have the fixture write `JSON.stringify` into a `data-*` attribute, or use a small JSON endpoint to read the values.

VERDICT: APPROVED WITH MINOR WARNINGS

---

## PR 11, run 1

[Pull request #11](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/11): Add an experimental pure Vite server mode. Model: claude-opus-5-5.

I have what I need, so I'm writing the review now.

## Summary
This PR adds `@nuxt/vite-server`, an experimental server builder that uses Vite alone. It builds the client, generates an `index.html` shell and writes a static SPA to `.output/public`. In dev it serves through Vite's middlewares plus a static and shell fallback. To make the server builder swappable it also adds:
- An internal `NuxtServerBuild` description: `setServerBuild` and `useServerBuild` in `@nuxt/kit/internal`, with types in `@nuxt/schema/internal`.
- A `tryUseNitro()` helper. Core, vite and pages code that used `useNitro()` now uses it or `useServerBuild()`.
- The `route-rules.mjs` template moved from nitro-server into the core templates.
- The `'nitro'` and `'vite'` shorthands for `server.builder`.

Blast radius: not required. The PR doesn't change money numbers or access (ownership, org scoping, roles). I checked the moved code paths anyway:
- **`route-rules.mjs`:** templates are generated after `bundleServer`, which runs before `ready` (`packages/nuxt/src/core/nuxt.ts:894`), so the moved template still sees the Nitro instance.
- **Callers that now use `tryUseNitro`:** `startWarmup`, `DevServerPlugin`, `useResolveFromPublicAssets` and `pages:extend` behave the same as before when Nitro is present.

## Findings
- **[Blocker]** `packages/vite-server/src/output.ts:34`: `[general/wrong-result]` In a build the client config has `base: './'` (`packages/vite/src/plugins/environments.ts:30`). So the emitted document links `./_nuxt/<hash>.js`, `./_nuxt/<hash>.css` and the import map entry `'./' + chunk.fileName` (`document.ts:811`); the new test asserts exactly this, `src="\./_nuxt/...`. The same HTML is then copied to `200.html` and `404.html` as the SPA fallback. When a static host serves that fallback for a nested path such as `/users/1`, the browser resolves `./_nuxt/x.js` to `/users/_nuxt/x.js`, which returns 404 and leaves a blank page. Every deep link or refresh more than one segment deep breaks. The single-segment `/about` case in the test hides it.
  Fix: emit absolute asset URLs in the document, using `joinURL(app.cdnURL || app.baseURL, buildAssetsDir, file)`. Either set the client `base` to the real base URL for this builder, or rewrite the document in `transformIndexHtml`/`writeStaticOutput`. Do the same for the import map entry. Add a test that loads `/a/b` from the fallback file.
- **[Blocker]** `packages/vite-server/src/output.ts:26`: `[general/wrong-result]` `getLayerDirectories()` returns the project layer first and extended layers after (`packages/kit/src/layers.ts:44`). Each `cp` overwrites the files before it, so the deepest base layer's public files win. Example: a project `public/favicon.ico` plus an extended layer's `public/favicon.ico` ships the layer's icon. That is the reverse of Nitro (first match in `publicAssets`) and of this PR's own dev server, which checks `publicDirs()` in order (`dev.ts:677`). Dev and build therefore serve different files.
  Fix: iterate `[...getLayerDirectories(nuxt)].reverse()` so the project layer is copied last, or copy with `force: false` in the existing order.
- **[Warning]** `packages/vite-server/src/output.ts:234`: the SPA fallback loop writes `index.html`, `200.html` and `404.html` unconditionally, after the user's public dirs were copied. A project that ships its own `public/404.html` or `public/200.html` loses it without a warning.
  Fix: skip `200.html` and `404.html` when the file already exists from a public dir, or log that it was replaced.
- **[Warning]** `packages/vite-server/src/dev.ts:698`: every request that neither Vite nor the static dirs serve gets the HTML shell with status 200. That includes missing `/_nuxt/*.js` or other asset requests, so a missing module shows up in the browser as an HTML MIME-type error instead of a 404. Static lookups also ignore `app.baseURL`, so with `baseURL: '/app/'` public files are never found in dev.
  Fix: return the shell only for navigation requests (`Accept: text/html`, no file extension, or not under `buildAssetsDir`), and strip `app.baseURL` before calling `serveStatic`.

VERDICT: REQUEST CHANGES

---

## PR 11, run 2

[Pull request #11](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/11): Add an experimental pure Vite server mode. Model: claude-opus-5-5.

## Summary
This PR adds an experimental `@nuxt/vite-server` builder (`server.builder: 'vite'`). It builds the client with Vite, generates the SPA document, serves it in dev through Vite middleware, and writes a static `.output/public` with `index.html`, `200.html` and `404.html` fallbacks. To make the server builder swappable, it also:
- adds `NuxtServerBuild` (`@nuxt/schema/internal`) with `setServerBuild`/`useServerBuild` (`@nuxt/kit/internal`) and a public `tryUseNitro`;
- moves the `route-rules.mjs` template from `nitro-server` into the core templates;
- changes the `useNitro()` callers in nuxt and vite to `tryUseNitro()` or `useServerBuild()`.

Blast radius: not required. The PR does not move a money number or change access, and no secrets or production writes are involved.

## Findings
- **[Blocker]** `packages/vite-server/src/document.ts:1009` (with `packages/vite/src/plugins/environments.ts:30` `base: './'` and `packages/vite-server/src/output.ts:1432`): `[general/wrong-result]` Deep links break when a static host serves the fallback page. The built document links every asset relatively (`./_nuxt/…`), including the `#entry` import map. The same file is then written as `200.html`/`404.html` for hosts to serve on any unknown path. On `/blog/post`, the browser resolves `./_nuxt/entry.js` to `/blog/_nuxt/entry.js`, which returns 404, so the app never boots. Every nested client route gets a blank page. The tests only cover `/` and `/about`, where relative and absolute resolve to the same URL.
  Fix: emit absolute asset URLs (`joinURL(app.baseURL, buildAssetsDir, …)`) for the vite-server document and import map, for example by setting the client `base` to `app.baseURL`. Add a test that fetches a two-segment route.
- **[Blocker]** `packages/vite-server/src/output.ts:1424`: `[general/wrong-result]` Layer public files overwrite the app's own public files in the build output. `getLayerDirectories()` lists the project first and extended layers after it. The loop copies them in that order with `cp`, so the last layer wins. If a file such as `favicon.ico` exists in both the app and a layer, the build ships the layer's copy. In dev (`dev.ts:875`), the first match wins, so dev shows the app's file and the build shows the layer's.
  Fix: copy the layers in reverse order (`[...getLayerDirectories(nuxt)].reverse()`), or skip files that already exist.
- **[Blocker]** `packages/vite-server/src/dev.ts:875`/`dev.ts:896`: `[general/wrong-result]` In dev, `app.baseURL` is ignored for public files. `serveStatic({ dir })` maps the raw request path, so with `app.baseURL: '/app/'` a request for `/app/static.txt` looks for `public/app/static.txt`. It misses and falls through to the HTML shell, so the image or text request gets a 200 with HTML. Nitro serves public assets under `baseURL`, so the two builders behave differently.
  Fix: strip `app.baseURL` from the request path before static lookup (and only serve the shell under `baseURL`). Add a fixture case with a non-root `baseURL`.
- **[Warning]** `packages/vite-server/src/output.ts:1422`: `writeStaticOutput` never clears `outputDir`/`publicDir`. Output left from an earlier Nitro build (`.output/server/index.mjs`) or an earlier vite-server build (old hashed `_nuxt` chunks) stays and gets deployed. The test at `test/vite-server-spa.test.ts` ("does not emit a server bundle") would also pass or fail depending on what was built before.
  Fix: run `rm(outputDir, { recursive: true, force: true })` before writing, as Nitro does.
- **[Warning]** `packages/nuxt/src/core/cache.ts:58-74` with `packages/vite-server/src/index.ts:1327`: vite-server forces `nitroViteEnvironment = true`, which turns on client-asset caching. That caching saves and restores files under `publicDir`. vite-server, however, reads the client build from `buildDir/dist/client` (`output.ts:1412-1416`). On a build-cache hit the client build is skipped and `dist/client` is never restored, so `writeStaticOutput` throws "Did the client build run?" or copies stale files. This is plausible but not run.
  Fix: point the vite-server cache at `buildDir/dist/client`, or turn off the client cache for this builder.
- **[Nit]** `packages/kit/src/nitro.ts:124`: the JSDoc says `tryUseNitro` returns `undefined` "for the static SPA builder". That builder is now `@nuxt/vite-server`, and the doc should name it.
  Fix: reword it to say "when `server.builder` is not backed by Nitro (such as `@nuxt/vite-server`)".

VERDICT: REQUEST CHANGES
