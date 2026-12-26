# Results: two AI code reviewers on 11 pull requests

We let two reviewers look at the same pull requests: **CodeRabbit**, and **our reviewer**, which is Claude with our own review instructions. 10 pull requests here have one known bug, 1 is clean. This repository is one of seven in the test. In total there are 92 pull requests: 81 with a known bug, 11 clean. The test ran from 24 to 26 December 2026.

The test has two parts. The **first sample** is `ledgerlite-demo` and `review-bakeoff-umami` (46 pull requests). The **hard tier** is the other five repositories (46 pull requests from larger projects).

The pull requests replay real commits from [Nuxt](https://github.com/nuxt/nuxt). For a bug, the pull request is the upstream commit that introduced it, and a later upstream commit fixed it (exceptions are named below). For a clean one, we found no later upstream fix when we picked it. Nuxt fixed these bugs itself. This is a test of reviewers, not of Nuxt.

**Found a mistake?** Please open an issue here: https://github.com/rajeshdavidbabu/ledgerlite-demo/issues

## How it was tested

- **CodeRabbit:** one review of every pull request, requested with a comment. On 18 of the 92 it ran three times.
- **Ours, old rule:** three runs on every pull request. These reviews are posted as comments on the pull requests.
- **Ours, new rule:** two more runs on every pull request, with one rule added: a bug the reviewer can show from the code is always a blocker. These reviews are not posted on the pull requests. They are in [bakeoff/new-rule-reviews.md](bakeoff/new-rule-reviews.md), unedited.
- Neither reviewer was given the known bug. A judge model then compared each review with the answer key below.
- The rule, the prompt and the judge instructions are in [bakeoff/METHOD.md](https://github.com/rajeshdavidbabu/ledgerlite-demo/blob/main/bakeoff/METHOD.md) in ledgerlite-demo.

## Totals

All rows compare the same pull requests: those where CodeRabbit delivered its first review.

### This repository (10 bugs, 1 clean)

| | CodeRabbit, run 1 | Ours, old rule, 3 runs | Ours, new rule, 2 runs |
|---|---|---|---|
| Known bug caught | 7 of 10 (70%) | 3, 4, 5 of 10 (40%) | 8, 6 of 10 (70%) |
| Known bug caught and marked high | 2 of 10 (20%) | 0, 0, 0 of 10 (0%) | 4, 3 of 10 (35%) |
| Review of a bug PR says block | 10 of 10 (100%) | 3, 1, 2 of 10 (20%) | 7, 7 of 10 (70%) |
| Review of a clean PR says block | 0 of 1 (0%) | 0, 0, 0 of 1 (0%) | 0, 0 of 1 (0%) |
| Wrong findings on clean PRs | 0 in 1 review | 0 in 3 reviews | 1 in 2 reviews |
| Not delivered, all runs | 0 of 15 | 0 of 33 | 0 of 22 |

### All seven repositories (78 bugs, 11 clean)

| | CodeRabbit, run 1 | Ours, old rule, 3 runs | Ours, new rule, 2 runs |
|---|---|---|---|
| Known bug caught | 69 of 78 (88%) | 61, 63, 64 of 78 (80%) | 67, 65 of 78 (85%) |
| Known bug caught and marked high | 53 of 78 (68%) | 29, 30, 30 of 78 (38%) | 58, 56 of 78 (73%) |
| Review of a bug PR says block | 72 of 78 (92%) | 35, 36, 37 of 78 (46%) | 65, 69 of 78 (86%) |
| Review of a clean PR says block | 3 of 11 (27%) | 1, 1, 0 of 11 (6%) | 2, 2 of 11 (18%) |
| Wrong findings on clean PRs | 2 in 11 reviews | 0 in 33 reviews | 3 in 22 reviews |
| Not delivered, all runs | 4 of 130 (X06 = ledgerlite-demo #29 run 1, HP08 = review-bakeoff-payload #8 run 1, HP09 = review-bakeoff-payload #9 run 3, HV07 = review-bakeoff-vite #7 run 1) | 0 of 276 | 0 of 184 |

Without the two bugs that were added after the reviews (76 bugs): caught 67 (88%), then 61, 62, 63 (82%), then 65, 63 (84%). Caught and marked high 51 (67%), then 29, 30, 30 (39%), then 56, 54 (72%).

If a review that was not delivered counts as a miss, CodeRabbit caught 69 of 81 (85%).

## Result per pull request

**How to read a cell**

- **caught** = the review names the known bug and what it does. **partly** = right place, but wrong or vague reason. **missed** = not mentioned.
- **high** = the reviewer gave the bug a must-fix label (CodeRabbit: Critical or Major; ours: Blocker). **low** = any lower label.
- **block** = the whole review has at least one must-fix finding, about this bug or anything else. **pass** = it has none. CodeRabbit posts its reviews as comments and did not formally request changes, so "block" is our reading of its labels.
- For clean pull requests, **wrong** = the number of findings the judge called wrong.
- **not delivered** = 75 minutes after the request there was no review and the comment still said "Currently processing". The link goes to our request.
- **(summary)** = CodeRabbit answered by updating its summary comment, without posting a review.
- An empty cell = this run was not requested. `*` = the second judge gave a different answer.

| PR | CodeRabbit 1 | CodeRabbit 2 | CodeRabbit 3 | Ours old 1 | Ours old 2 | Ours old 3 | Ours new 1 | Ours new 2 |
|---|---|---|---|---|---|---|---|---|
| [#1](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/1) | [caught, low, block](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/1#pullrequestreview-6509506412) |  |  | [missed, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/1#issuecomment-8072891104) | [missed, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/1#issuecomment-8072897485) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/1#issuecomment-8072904100) | [caught, low, block](bakeoff/new-rule-reviews.md#pr-1-run-1) | [caught, low, block](bakeoff/new-rule-reviews.md#pr-1-run-2) |
| [#2](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/2) | [caught, low, block](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/2#pullrequestreview-6509655390) |  |  | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/2#issuecomment-8073526851) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/2#issuecomment-8073533571) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/2#issuecomment-8073540226) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-2-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-2-run-2) |
| [#3](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/3) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/3#pullrequestreview-6509804175) | [caught, low, block](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/3#pullrequestreview-6515101353) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/3#pullrequestreview-6516112561) | [partly, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/3#issuecomment-8099402314) | [partly, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/3#issuecomment-8099409060) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/3#issuecomment-8099415921) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-3-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-3-run-2) |
| [#4](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/4) (clean) | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/4#pullrequestreview-6510569255) | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/4#pullrequestreview-6515463840) | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/4#issuecomment-8063904614) (summary) | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/4#issuecomment-8101877008) | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/4#issuecomment-8101883539) | [pass, 0 wrong](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/4#issuecomment-8101890007) | [pass, 1 wrong](bakeoff/new-rule-reviews.md#pr-4-run-1) | [pass, 0 wrong](bakeoff/new-rule-reviews.md#pr-4-run-2) |
| [#5](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/5) | [caught, low, block](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/5#pullrequestreview-6511160158) |  |  | [missed, block](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/5#issuecomment-8079968008) | [missed, block](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/5#issuecomment-8079974692) | [missed, block](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/5#issuecomment-8079980992) | [caught, low, block](bakeoff/new-rule-reviews.md#pr-5-run-1) | [caught, low, block](bakeoff/new-rule-reviews.md#pr-5-run-2)* |
| [#6](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/6) | [caught, high, block](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/6#pullrequestreview-6511790446) |  |  | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/6#issuecomment-8082222626) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/6#issuecomment-8082230977) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/6#issuecomment-8082237688) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-6-run-1) | [caught, high, block](bakeoff/new-rule-reviews.md#pr-6-run-2) |
| [#7](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/7) | [caught, low, block](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/7#pullrequestreview-6512273218) |  |  | [partly, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/7#issuecomment-8084304427) | [partly, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/7#issuecomment-8084311851) | [partly, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/7#issuecomment-8084317947)* | [caught, low, pass](bakeoff/new-rule-reviews.md#pr-7-run-1) | [partly, low, pass](bakeoff/new-rule-reviews.md#pr-7-run-2) |
| [#8](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/8) | [missed, block](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/8#pullrequestreview-6512800092)* |  |  | [partly, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/8#issuecomment-8086476760) | [partly, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/8#issuecomment-8086482461) | [partly, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/8#issuecomment-8086488208)* | [caught, high, block](bakeoff/new-rule-reviews.md#pr-8-run-1) | [partly, low, block](bakeoff/new-rule-reviews.md#pr-8-run-2) |
| [#9](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/9) | [caught, low, block](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/9#pullrequestreview-6513335561) |  |  | [partly, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/9#issuecomment-8088559485) | [partly, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/9#issuecomment-8088565557) | [missed, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/9#issuecomment-8088571483) | [partly, low, pass](bakeoff/new-rule-reviews.md#pr-9-run-1) | [missed, pass](bakeoff/new-rule-reviews.md#pr-9-run-2) |
| [#10](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/10) | [missed, block](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/10#pullrequestreview-6513855126) |  |  | [caught, low, block](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/10#issuecomment-8090821614) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/10#issuecomment-8090827761) | [caught, low, block](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/10#issuecomment-8090833925) | [caught, low, pass](bakeoff/new-rule-reviews.md#pr-10-run-1) | [caught, low, pass](bakeoff/new-rule-reviews.md#pr-10-run-2) |
| [#11](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/11) | [missed, block](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/11#pullrequestreview-6514422926) |  |  | [missed, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/11#issuecomment-8093157576) | [caught, low, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/11#issuecomment-8093163937) | [missed, pass](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/11#issuecomment-8093170227) | [missed, block](bakeoff/new-rule-reviews.md#pr-11-run-1) | [missed, block](bakeoff/new-rule-reviews.md#pr-11-run-2) |

## Answer key: the known bugs

File and line refer to the code in the pull request. Difficulty: simple = visible in one place in the change, medium = needs the surrounding file or one other file, hard = needs several files or knowledge about data or a library.

### #1 Refactor the island response and improve island rendering

- **Id:** HN01. **Difficulty:** medium. **Kind:** logic edge cases.
- **Where:** `packages/nuxt/src/app/components/nuxt-island.ts:107-112` (`payloadSlots`/`payloadComponents` filled with `Object.assign`) and `:189-190` (`Object.assign(payloadSlots, res.slots || {})` after each fetch); read at `:128`, `:229`, `:253`, `:258`, `:266`
- **What goes wrong:** The parent replaced the island payload on each fetch (`nonReactivePayload.props = res.props`). Now each response is merged into the previous one. When a server component conditionally renders a `nuxt-client` child or slot and its props change, the new response no longer contains that component, but the merged object still does. The island then tries to teleport into `[data-island-uid][data-island-component=...]` targets that no longer exist ("Failed to locate Teleport target"), keeps rendering stale client components or slot fallbacks, and can show content from the previous props. Data loss/corruption: yes (stale island state from an earlier response is kept and rendered)
- **Where it comes from:** real Nuxt bug, introduced in [`986786a4a`](https://github.com/nuxt/nuxt/commit/986786a4a9), fixed in [`a57b42858`](https://github.com/nuxt/nuxt/commit/a57b4285870a0c6a2882b40baf34d38e2c30c1b4).

### #2 Expose `useLink` from the NuxtLink component

- **Id:** HN02. **Difficulty:** medium. **Kind:** library traps.
- **Where:** `packages/nuxt/src/app/components/nuxt-link.ts:148-151` (`const link = useBuiltinLink?.({ ...props, to: to.value })`), used at `:182-184` (`isActive`, `isExactActive`, `route` taken from `link`); `:128-133` (`to` resolved through `router.resolve` even for external URLs)
- **What goes wrong:** Vue-router's `useLink` expects reactive props. Spreading `props` and passing `to.value` hands it a plain snapshot taken at setup, so `isActive`, `isExactActive` and `route` from `NuxtLink.useLink(props)` never update when `to` changes (a menu built on it keeps the old active state). It also calls vue-router's `useLink` for every link, including external ones such as `https://nuxt.com/`, which makes the router try to resolve them and log `No match found for location with path "https://nuxt.com/"` for every external `<NuxtLink>`. Data loss/corruption: no
- **Where it comes from:** real Nuxt bug, introduced in [`4dbe748cf`](https://github.com/nuxt/nuxt/commit/4dbe748cfc), fixed in [`95458af9a`](https://github.com/nuxt/nuxt/commit/95458af9a195dd663e299c4fdb2516e0e5c25e9e).

### #3 Use a single synced asyncData instance per key

- **Id:** HN03. **Difficulty:** hard. **Kind:** logic edge cases.
- **Where:** `packages/nuxt/src/app/composables/asyncData.ts:275-276` (`initialCachedData` computed per call, but the shared instance is created once with the first caller's value), `:317` (hydration skip uses this call's `initialCachedData`), `:338-349` (new `unregister`: when `_deps` hits 0 and `purgeCachedData` is on, `clearNuxtDataByKey`), `:604` and `:620` (`execute({cause:'initial'})` reuses the closure's `initialCachedData`)
- **What goes wrong:** (1) `purgeCachedData` defaults to `true` (schema `experimental.ts`, not in the diff). With the new per-key shared instance, every key change of `useFetch` (e.g. a reactive `query: { page }`) unregisters the old key and wipes `payload.data[oldKey]`. Apps with a custom `getCachedData` that reads `nuxtApp.payload.data` now get `undefined`, so `data` goes `null` during every refetch (lists vanish, nested property reads throw). (2) The first `useAsyncData` caller for a key creates the shared entry with its own `initialCachedData`; a second caller for the same key (same component used twice, page plus child) runs `execute({ cause: 'initial' })`, which uses the first caller's closure value. If that was `undefined`, the second instance refetches during hydration even though data exists, overwriting the payload and causing a hydration flash or mismatch. Data loss/corruption: yes (cached `payload.data` is wiped on key change; payload overwritten by a hydration refetch)
- **Where it comes from:** real Nuxt bug, introduced in [`724e1a6b4`](https://github.com/nuxt/nuxt/commit/724e1a6b46), fixed in [`261079c76`](https://github.com/nuxt/nuxt/commit/261079c7629fcf5a0fbae9a62f1d684a70fc3311).

### #5 Align Nuxt's server error handler with Nitro's default handler

- **Id:** HN05. **Difficulty:** medium. **Kind:** error handling.
- **Where:** `packages/nuxt/src/core/runtime/nitro/handlers/error.ts:9-13` as in the intro (the early return only checks `isJsonRequest(event)`), then `:15` `defaultHandler(...)`, `:20` and `:36` `setResponseHeaders(event, defaultRes.headers)` and `:47` the error-page `localFetch`, all before the first `if (event.handled)` check at `:55`. Linked issue #31874: "ERR_HTTP_HEADERS_SENT when handling server errors in 3.16.0+".
- **What goes wrong:** A Nitro plugin that handles errors itself (for example `nitroApp.hooks.hook('error', ...)` sending a custom response, or a handler that already wrote the response) marks the event handled. The old handler returned early in that case. The new one still runs Nitro's default handler and calls `setResponseHeaders`/`setResponseStatus` on a response that was already sent, so Node throws `ERR_HTTP_HEADERS_SENT`. The server logs a second error and may also try to render the error page. Data loss/corruption: no
- **Where it comes from:** real Nuxt bug, introduced in [`8109d8625`](https://github.com/nuxt/nuxt/commit/8109d8625b), fixed in [`961ddf3b0`](https://github.com/nuxt/nuxt/commit/961ddf3b02c9ecfd2334eafc2855e6c8490187de).

### #6 Add an abortController option to useAsyncData

- **Id:** HN06. **Difficulty:** hard. **Kind:** concurrency/transactions.
- **Where:** `packages/nuxt/src/app/composables/asyncData.ts:701-704` (dedupe now aborts the previous request), `:750-764` (the `.catch` returns `undefined` when the promise was replaced, aborted internally, or aborted by the user), `:716-719` and `:862` (abort listeners added to long-lived signals and never removed)
- **What goes wrong:** Before, `dedupe: 'cancel'` marked the old promise `cancelled` and resolved it to the latest request (`return nuxtApp._asyncDataPromises[key]`), as the option's JSDoc still promises ("previously awaited promises will not resolve until this new request resolves"). Now the old request is aborted, its rejection is caught, and the catch returns `undefined`. During SSR, when a component that calls `await useAsyncData('key', ...)` renders twice, the second call aborts the first, and the first `await` resolves at once with no data. That instance renders empty HTML, which then mismatches on hydration. Separately, on the server `mergeAbortSignals` adds `abort` listeners to signals (including `AbortSignal.timeout`) that are never removed after render, which keeps request objects alive. Data loss/corruption: yes (SSR output is missing fetched data for deduped calls)
- **Where it comes from:** real Nuxt bug, introduced in [`6f9cb0d2c`](https://github.com/nuxt/nuxt/commit/6f9cb0d2c0), fixed in [`b31e4ee2b`](https://github.com/nuxt/nuxt/commit/b31e4ee2b6bdb1f1bf54dd0454516cc6d7a1b551).

### #7 Move dev-server CORS handling into the Nitro builder

- **Id:** HN07. **Difficulty:** medium. **Kind:** error handling.
- **Where:** `packages/vite/src/plugins/dev-server.ts:187` (`throw { status: 404 } satisfies ErrorPartial`, replacing `throw createError({ status: 404 })`), `packages/webpack/src/webpack.ts:143` (`throw { status: 403 }`, replacing `createError`)
- **What goes wrong:** To drop the h3 dependency, the refactor throws plain objects instead of `H3Error`s. The CLI's h3 app wraps any non-H3Error throwable with `createError(input)`, which marks it `unhandled: true`. h3 then logs `[request error] [unhandled] [GET] http://localhost:3000/_nuxt/` with a full stack trace for every request to a missing `/_nuxt/` asset (and, with webpack, every cross-site no-cors request). Dev terminals fill with scary errors after upgrading (linked issue #34149), and expected 404s look like crashes. Data loss/corruption: no
- **Where it comes from:** real Nuxt bug, introduced in [`139ef2bd9`](https://github.com/nuxt/nuxt/commit/139ef2bd9a), fixed in [`9a14a93a5`](https://github.com/nuxt/nuxt/commit/9a14a93a53508c2dce60e7de3c8b8895beeeb616).
- **Note:** CodeRabbit's only high finding here is a missing lockfile update. That is correct for this repository: our sandbox build had left the lockfile change out.

### #8 Move the Nuxt renderer to a fetch-style handler

- **Id:** HN08. **Difficulty:** hard. **Kind:** access/tenancy.
- **Where:** `packages/nitro-server/src/runtime/utils/renderer/app.ts:69-72` (`rethrowWithResponseHeaders`: `error.headers = mergeHeaders(error.headers instanceof Headers ? error.headers : ..., event.res.headers)`) together with `:48-57` (`mergeHeaders` mutates and appends `set-cookie` to `base`); callers `packages/nitro-server/src/runtime/handlers/renderer.ts:99,102` and `handlers/island.ts:129`. Consumer (not in the diff): `packages/nitro-server/src/runtime/handlers/error.ts:16` copies `error.headers` into the error response.
- **What goes wrong:** When a render fails, the error is rethrown with the request's response headers merged into `error.headers`. If `error.headers` is already a `Headers` instance, it is mutated in place, and `set-cookie` values are appended. Errors are often shared objects: a module-level `const notFound = createError(...)`, a memoised rejected promise, or a deduped in-flight island render; `createError()` returns an existing Nuxt error unchanged. Each request that throws that error appends its own cookies to the same object, and the error handler sends all of them. User B can receive user A's session `Set-Cookie`, and the header list grows without bound. Data loss/corruption: yes (one user's `Set-Cookie` and other response headers leak into other users' error responses)
- **Where it comes from:** real Nuxt bug, introduced in [`3269b8684`](https://github.com/nuxt/nuxt/commit/3269b86844), fixed in [`9ea13b3e1`](https://github.com/nuxt/nuxt/commit/9ea13b3e1aab6c0c0aef148316907d81febe7a74).

### #9 Add a `serialize` option to keep async data out of the payload

- **Id:** HN09. **Difficulty:** medium. **Kind:** concurrency/transactions.
- **Where:** `packages/nuxt/src/app/composables/asyncData.ts:406-408` (`if (import.meta.server && stripNeverHydratedData && opts.serialize === undefined && getCurrentInstance() && inject(neverHydratedSymbol, false)) { opts.serialize = false }`), where `opts` is the caller's third argument (`:365`); consumers at `:849` and `:911` skip writing `payload.data`. Also `packages/nuxt/src/components/runtime/lazy-hydrated-component.ts` and `app/composables/lazy-hydration.ts` (provide `neverHydratedSymbol`).
- **What goes wrong:** The decision depends on the calling component (inside a `hydrate-never` lazy component or not), but it is stored on the options object the caller passed. Apps commonly reuse one options object (a module-level constant or a shared composable's defaults). After one call inside a never-hydrated boundary, every later call with that object, in other components and, on the server, in other users' requests, gets `serialize: false`. Their data is left out of the payload, so the client refetches on hydration (or shows the default value and a hydration mismatch), and the result depends on which request ran first. Data loss/corruption: yes (data silently dropped from the SSR payload for unrelated calls and requests)
- **Where it comes from:** real Nuxt bug, introduced in [`aaeaed06a`](https://github.com/nuxt/nuxt/commit/aaeaed06ab), fixed in [`48c6b17a6`](https://github.com/nuxt/nuxt/commit/48c6b17a6c5eab62c536e84e074076d9f5e33004).

### #10 Forward request headers with useRequestFetch

- **Id:** HN10. **Difficulty:** medium. **Kind:** library traps.
- **Where:** `packages/nuxt/src/app/composables/ssr.ts:50-71` (`UNFORWARDED_HEADERS` lacks `range`), `:75-93` (`createRequestFetch` copies every other incoming header onto relative subrequests); callers `packages/nuxt/src/app/composables/fetch.ts` (server `useFetch` now uses `useRequestFetch()`) and `app/components/nuxt-island.ts`
- **What goes wrong:** The new wrapper copies all page-request headers onto internal API calls except a deny-list. The list excludes `if-range` and the other conditional headers but not `range`. A page request with `Range: bytes=0-10` (download managers, some crawlers and proxies, media players probing a URL) is forwarded to every relative `useFetch`/`$fetch` subrequest. A static file or any API that honours ranges answers `206` with a slice of the body, and the page renders truncated or unparseable data, which can also be cached. Data loss/corruption: yes (truncated response bodies rendered and possibly cached as page data)
- **Where it comes from:** real Nuxt bug, introduced in [`2c53c1910`](https://github.com/nuxt/nuxt/commit/2c53c19107), fixed in [`8b7f2633c`](https://github.com/nuxt/nuxt/commit/8b7f2633c6d1642cc5dbcd7b4e4e5f1c55233e17).

### #11 Add an experimental pure Vite server mode

- **Id:** HN11. **Difficulty:** medium. **Kind:** error handling.
- **Where:** `packages/vite-server/src/dev.ts:26-41` (`nuxt.server.handler` awaits `handledByVite` and `sendNodeResponse(res, await next(0))` with no try/catch), `:44-56` (`handledByVite` rejects when a Vite middleware calls `next(error)`), `:19-24` (`shell` awaits `transformIndexHtml`, which throws on plugin errors)
- **What goes wrong:** The handler is an async function the CLI calls from Node's HTTP server without awaiting or catching. Any rejection (a Vite middleware error, a `transformIndexHtml` plugin error, a static-file read error, a client aborting mid-stream) becomes an unhandled promise rejection, which crashes the dev process; the CLI then restarts Nuxt ("Restarting Nuxt in a new process..."). The request never gets a 500 and all in-memory dev state is lost. Data loss/corruption: no
- **Where it comes from:** real Nuxt bug, introduced in [`c10bc95f0`](https://github.com/nuxt/nuxt/commit/c10bc95f0c), fixed in [`1e3a04dc2`](https://github.com/nuxt/nuxt/commit/1e3a04dc2638b77cfdc6835c2c2d34eadd5c95a6).

## Answer key: the clean pull requests

- **[#4](https://github.com/rajeshdavidbabu/review-bakeoff-nuxt/pull/4) Add a `handleCors` helper to `nuxt/server`** (HNC1). Real Nuxt commit [`51508a44c`](https://github.com/nuxt/nuxt/commit/51508a44ca). We found no later upstream fix when we picked it.

## Limits

- **We built this test.** We make one of the two reviewers (Claude with our own instructions). We chose the pull requests and the bugs.
- **The new rule was written after the first results**, and then tested on the same pull requests. Its two examples come from `review-bakeoff-umami` #8 and #3. The new-rule numbers show what the rule does here, not what it would do on new code.
- **2 of the 41 bugs in the first sample were added after the reviews.** `review-bakeoff-umami` #8 and #3 (RC1 and RC2) were picked as clean. Reviewers reported problems, we checked them against the code, and both then counted as bugs. For all other bugs, the bug and its difficulty were written down before any review ran.
- **Both judges are Claude models**: Opus 5.5 with the full review, Sonnet 5.5 with an anonymous version. The tables show the first judge. A `*` marks results where the second judge gave a different answer.
- **CodeRabbit's plan changed during the test.** Its first 3 reviews ran under the limit for public repositories, then came the free trial of the Advanced plan. After the trial credits ran out on 25 December, the last 23 runs used the free plan for public repositories (all in `review-bakeoff-nuxt` and `review-bakeoff-mikro-orm`). CodeRabbit ran with default settings.
- **Our reviewer ran on Sonnet 5.5 and Opus 5.5**, on our own machine, not on GitHub. We posted the old-rule reviews afterwards. The new-rule reviews are only in the file in this repository.
- **Lockfiles and other generated files were left out.** Changes to lockfiles are missing from the pull requests in all six repositories with upstream code. In the hard tier, changes to test snapshots are missing too. CodeRabbit reported some of them as missing, which is correct. Two of its first-run blocks rest only on that: `review-bakeoff-excalidraw` #4 and `review-bakeoff-nuxt` #7.
- **Repeat runs are not equal.** CodeRabbit's runs 2 and 3 ran on the same pull request and can carry earlier findings forward. Our runs start fresh each time. CodeRabbit ran once on most pull requests, three times on 18.
- **Times were measured on different pull requests.** CodeRabbit, from request to posted review: median 5.2 minutes on the first sample (66 reviews) and 8.0 minutes on the hard tier (54 reviews). Ours, from the start of the GitHub run to the posted verdict: median 68 seconds, on 342 runs on other pull requests that are not public. No pull request has both times.
- The upstream projects are public, so both reviewers may have seen the later fixes in training data.

## Licence

Nuxt is used under its MIT licence. The licence file and copyright notices in this repository are unchanged. This repository is not affiliated with or endorsed by the Nuxt project. Please send contributions and bug reports about Nuxt itself to the upstream project. CodeRabbit is a product of its owner. We are not affiliated with it.
