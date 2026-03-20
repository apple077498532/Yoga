# Test Coverage Analysis: Yoga AI Assistant

## Current State

**Test coverage: 0%** — The codebase has no tests whatsoever. There are no test files,
no test framework configured, and no CI/coverage tooling.

The application is a single-page HTML app (`index.html`) with ~200 lines of embedded
JavaScript implementing a yoga pose search assistant.

---

## Codebase Components

| Component | Location | Lines | Description |
|-----------|----------|-------|-------------|
| Pose Database | `index.html:142-197` | ~55 | Array of 24 pose objects with metadata |
| Intent Processor | `index.html:202-280` | ~78 | Search/filter logic (`processIntent()`) |
| Quick Ask Helper | `index.html:282-285` | ~4 | Delegates to `processIntent()` |
| Stick Figure Renderer | `index.html:290-301` | ~12 | Canvas drawing utility (`stick()`) |
| Gallery Renderer | `index.html:303-338` | ~35 | DOM construction (`renderGallery()`) |

---

## Proposed Test Plan

### Priority 1: Core Search Logic (`processIntent`)

This is the heart of the application and the highest-value target for testing. It has
three distinct code paths, each with complex matching behavior.

**What to test:**

1. **"All" keyword detection** (line 210-215)
   - Inputs like `"全部"`, `"all"`, `"list"`, `"所有"`, `"清單"`, `"everything"`
     should return all 24 poses.
   - Partial matches: `"全部體式"` should also trigger.
   - Case insensitivity: `"ALL"`, `"List"` should work (input is lowercased).

2. **Contextual mappings** (line 218-263) — 7 rule sets:
   - `坐骨/屁股痛/梨狀肌/腿麻` → sciatica-related poses
   - `心情/鬱悶/煩/焦慮/壓力/累` → backbends + restorative
   - `生理期/經痛/月經/大姨媽` → restorative (no inversions)
   - `初學者/新手/簡單/入門` → beginner/foundation poses
   - `核心/肚子/瘦/馬甲線` → core poses
   - `肩/頸/脖子/酸/駝背` → shoulder/neck poses
   - `幻椅/大腿/腿力` → chair pose

   For each mapping, verify:
   - Correct poses are included in results
   - Poses that should NOT appear are excluded
   - The appropriate AI response message is displayed
   - **Menstruation filter specifically excludes inversions** (critical health logic)

3. **General keyword search** (line 266-279)
   - Matches against `name`, `kw`, `tags`, and `engage` fields
   - Returns correct count
   - Empty results produce the "not found" fallback message

4. **Edge cases:**
   - Empty input (should return early, line 204)
   - Input that matches multiple mapping rules (first match wins)
   - Input with mixed Chinese/English characters
   - Very long input strings

### Priority 2: Pose Data Integrity

The pose database is a critical data structure. Malformed entries cause runtime errors.

**What to test:**

1. **Schema validation** — Every pose object must have:
   - `id` (string, unique)
   - `name` (non-empty string)
   - `en` (non-empty string)
   - `tags` (non-empty array of strings)
   - `kw` (string)
   - `engage` (non-empty array)
   - `stretch` (non-empty array)
   - `note` (non-empty string)
   - `draw` (function)

2. **Uniqueness** — No duplicate `id` values.

3. **Referential integrity** — Keywords used in mapping filters actually exist in
   pose data (e.g., `kw.includes('坐骨')` should match at least one pose).

4. **Completeness** — Expected pose count (currently 24).

### Priority 3: Gallery Rendering (`renderGallery`)

**What to test:**

1. Renders correct number of cards for a given pose list.
2. Each card contains: pose name, English name, tags, canvas, and back-side anatomy.
3. Empty list renders no cards and hides the count badge.
4. Count badge displays correct number.
5. Canvas elements are created with correct dimensions (120x110).

### Priority 4: Drawing Utility (`stick`)

**What to test:**

1. `stick()` calls canvas API methods in correct order (arc, moveTo, lineTo, stroke).
2. Handles `null` limb segments gracefully (legs/arms can be null).
3. Sets correct styles (strokeStyle, lineWidth, lineCap, lineJoin).

### Priority 5: Integration / E2E

**What to test:**

1. Page loads and renders all 24 poses initially.
2. Typing a query and pressing Enter filters the gallery.
3. Clicking a suggestion chip fills the input and triggers search.
4. Card flip interaction shows anatomy details on hover.

---

## Recommended Test Setup

### Framework

Since this is a vanilla JS app with DOM interaction, the recommended stack is:

- **[Jest](https://jestjs.io/)** + **[jsdom](https://github.com/jsdom/jsdom)** for
  unit tests of pure logic (search, data validation)
- **[Playwright](https://playwright.dev/)** or **[Cypress](https://cypress.io/)** for
  E2E tests (rendering, interaction, card flip)

### File Structure

```
Yoga/
├── index.html
├── package.json          # (new) test dependencies
├── jest.config.js        # (new) jest config
├── tests/
│   ├── unit/
│   │   ├── processIntent.test.js    # Priority 1
│   │   ├── poseData.test.js         # Priority 2
│   │   └── renderGallery.test.js    # Priority 3
│   └── e2e/
│       └── app.spec.js              # Priority 5
```

### Refactoring Needed

To make the code testable, the JavaScript should be extracted from `index.html` into
a separate module:

```
Yoga/
├── index.html            # imports app.js via <script src="...">
├── src/
│   ├── poses.js          # exports: poses array
│   ├── search.js         # exports: processIntent, quickAsk
│   ├── render.js         # exports: renderGallery, stick
│   └── app.js            # entry point, wires everything together
```

This separation enables importing individual functions into test files without
requiring a full browser environment for unit tests.

---

## Risk Assessment

| Gap | Risk | Impact |
|-----|------|--------|
| No search logic tests | Broken queries go unnoticed | Users get wrong/no results |
| No data validation | Malformed pose crashes rendering | Blank cards, JS errors |
| Menstruation filter untested | Inversions shown during period | **Health safety concern** |
| No rendering tests | UI regression undetected | Broken card layout |
| No E2E tests | Full flow breakage | App unusable after changes |

The **menstruation filter** (Priority 1, mapping 3) is the most critical gap — it
filters out inversions (shoulderstand, plow) for health reasons. A regression here
could surface harmful recommendations.

---

## Summary

| Priority | Area | Est. Test Count | Value |
|----------|------|-----------------|-------|
| P1 | Search/Intent Logic | ~25-30 tests | Highest — core functionality |
| P2 | Pose Data Integrity | ~8-10 tests | High — prevents runtime errors |
| P3 | Gallery Rendering | ~6-8 tests | Medium — UI correctness |
| P4 | Drawing Utility | ~4-5 tests | Low — visual only |
| P5 | E2E Integration | ~5-6 tests | Medium — full flow confidence |
| **Total** | | **~48-59 tests** | |

Starting with P1 and P2 would cover the most critical business logic with the least
setup effort, especially if the JS is extracted into importable modules first.
