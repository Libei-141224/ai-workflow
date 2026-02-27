# Key Hop (H5 Rhythm Runner) Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build an MVP PC-browser H5 rhythm lane-runner game (90-second session) with arrow-key timing judgment, score/combo/life systems, and local best-score persistence.

**Architecture:** Use a single-page Canvas game with a deterministic game loop, time-window judgment, and modular core systems (`BeatScheduler`, `JudgeSystem`, `ScoreSystem`, `LifeSystem`). Keep rendering and gameplay logic separated to allow stable testing of core logic without browser animation dependencies.

**Tech Stack:** HTML5 Canvas, TypeScript, Vite, Vitest, Playwright

---

### Task 1: Scaffold Project And Test Baseline

**Files:**
- Create: `package.json`
- Create: `tsconfig.json`
- Create: `vite.config.ts`
- Create: `index.html`
- Create: `src/main.ts`
- Create: `src/game/GameApp.ts`
- Create: `tests/unit/smoke.test.ts`

**Step 1: Write the failing test**

```ts
import { describe, expect, it } from "vitest";

describe("smoke", () => {
  it("runs test suite", () => {
    expect(true).toBe(true);
  });
});
```

**Step 2: Run test to verify it fails**

Run: `npm test`
Expected: FAIL because test runner scripts/dependencies are not configured yet.

**Step 3: Write minimal implementation**

```ts
// src/main.ts
import { GameApp } from "./game/GameApp";

new GameApp().mount("#app");
```

```ts
// src/game/GameApp.ts
export class GameApp {
  mount(selector: string) {
    const el = document.querySelector(selector);
    if (!el) throw new Error("app root not found");
    el.innerHTML = "<canvas id='game' width='960' height='540'></canvas>";
  }
}
```

**Step 4: Run test to verify it passes**

Run: `npm test`
Expected: PASS with at least `smoke.test.ts`.

**Step 5: Commit**

```bash
git add package.json tsconfig.json vite.config.ts index.html src/main.ts src/game/GameApp.ts tests/unit/smoke.test.ts
git commit -m "chore: scaffold key hop project with test baseline"
```

### Task 2: Implement Pure Judge System With TDD

**Files:**
- Create: `src/game/core/judge.ts`
- Test: `tests/unit/judge.test.ts`

**Step 1: Write the failing test**

```ts
import { describe, expect, it } from "vitest";
import { judgeHit } from "../../src/game/core/judge";

describe("judgeHit", () => {
  it("returns perfect inside perfect window", () => {
    expect(judgeHit(1000, 1008)).toBe("perfect");
  });
  it("returns good inside good window", () => {
    expect(judgeHit(1000, 1048)).toBe("good");
  });
  it("returns miss outside good window", () => {
    expect(judgeHit(1000, 1100)).toBe("miss");
  });
});
```

**Step 2: Run test to verify it fails**

Run: `npm test -- tests/unit/judge.test.ts`
Expected: FAIL with module/function not found.

**Step 3: Write minimal implementation**

```ts
export type JudgeResult = "perfect" | "good" | "miss";

const PERFECT_WINDOW_MS = 16;
const GOOD_WINDOW_MS = 56;

export function judgeHit(beatMs: number, inputMs: number): JudgeResult {
  const delta = Math.abs(inputMs - beatMs);
  if (delta <= PERFECT_WINDOW_MS) return "perfect";
  if (delta <= GOOD_WINDOW_MS) return "good";
  return "miss";
}
```

**Step 4: Run test to verify it passes**

Run: `npm test -- tests/unit/judge.test.ts`
Expected: PASS.

**Step 5: Commit**

```bash
git add src/game/core/judge.ts tests/unit/judge.test.ts
git commit -m "feat: add timing judge system"
```

### Task 3: Score/Combo/Life Core Logic With TDD

**Files:**
- Create: `src/game/core/score.ts`
- Create: `src/game/core/life.ts`
- Test: `tests/unit/score-life.test.ts`

**Step 1: Write the failing test**

```ts
import { describe, expect, it } from "vitest";
import { applyJudgeToScore } from "../../src/game/core/score";
import { applyJudgeToLife } from "../../src/game/core/life";

describe("score and life", () => {
  it("increments combo and score on perfect", () => {
    const out = applyJudgeToScore({ score: 0, combo: 0, multiplier: 1 }, "perfect");
    expect(out.combo).toBe(1);
    expect(out.score).toBeGreaterThan(0);
  });
  it("breaks combo and decreases life on miss", () => {
    const scoreOut = applyJudgeToScore({ score: 100, combo: 5, multiplier: 2 }, "miss");
    const lifeOut = applyJudgeToLife({ life: 3 }, "miss");
    expect(scoreOut.combo).toBe(0);
    expect(lifeOut.life).toBe(2);
  });
});
```

**Step 2: Run test to verify it fails**

Run: `npm test -- tests/unit/score-life.test.ts`
Expected: FAIL because modules do not exist.

**Step 3: Write minimal implementation**

```ts
// score.ts
type JudgeResult = "perfect" | "good" | "miss";
type ScoreState = { score: number; combo: number; multiplier: number };

export function applyJudgeToScore(state: ScoreState, result: JudgeResult): ScoreState {
  if (result === "miss") return { ...state, combo: 0, multiplier: 1 };
  const combo = state.combo + 1;
  const multiplier = 1 + Math.floor(combo / 10) * 0.1;
  const base = result === "perfect" ? 100 : 60;
  return { score: Math.round(state.score + base * multiplier), combo, multiplier };
}
```

```ts
// life.ts
type JudgeResult = "perfect" | "good" | "miss";
type LifeState = { life: number };

export function applyJudgeToLife(state: LifeState, result: JudgeResult): LifeState {
  if (result !== "miss") return state;
  return { life: Math.max(0, state.life - 1) };
}
```

**Step 4: Run test to verify it passes**

Run: `npm test -- tests/unit/score-life.test.ts`
Expected: PASS.

**Step 5: Commit**

```bash
git add src/game/core/score.ts src/game/core/life.ts tests/unit/score-life.test.ts
git commit -m "feat: add score combo and life core logic"
```

### Task 4: Beat Scheduler And Difficulty Director

**Files:**
- Create: `src/game/core/beatScheduler.ts`
- Create: `src/game/core/difficulty.ts`
- Test: `tests/unit/beatScheduler.test.ts`

**Step 1: Write the failing test**

```ts
import { describe, expect, it } from "vitest";
import { createBeatTimeline } from "../../src/game/core/beatScheduler";

describe("createBeatTimeline", () => {
  it("creates 90-second timeline", () => {
    const beats = createBeatTimeline(90_000);
    expect(beats.length).toBeGreaterThan(0);
    expect(beats[0].timeMs).toBeGreaterThanOrEqual(0);
    expect(beats.at(-1)!.timeMs).toBeLessThanOrEqual(90_000);
  });
});
```

**Step 2: Run test to verify it fails**

Run: `npm test -- tests/unit/beatScheduler.test.ts`
Expected: FAIL.

**Step 3: Write minimal implementation**

```ts
const DIRECTIONS = ["ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight"] as const;
export type BeatEvent = { timeMs: number; key: (typeof DIRECTIONS)[number] };

export function createBeatTimeline(totalMs: number): BeatEvent[] {
  const out: BeatEvent[] = [];
  for (let t = 0; t <= totalMs; t += 500) {
    const key = DIRECTIONS[(t / 500) % DIRECTIONS.length];
    out.push({ timeMs: t, key });
  }
  return out;
}
```

**Step 4: Run test to verify it passes**

Run: `npm test -- tests/unit/beatScheduler.test.ts`
Expected: PASS.

**Step 5: Commit**

```bash
git add src/game/core/beatScheduler.ts src/game/core/difficulty.ts tests/unit/beatScheduler.test.ts
git commit -m "feat: add beat scheduler and timeline generation"
```

### Task 5: Integrate Runtime Loop And Keyboard Input

**Files:**
- Modify: `src/game/GameApp.ts`
- Create: `src/game/runtime/GameLoop.ts`
- Create: `src/game/runtime/InputManager.ts`
- Test: `tests/unit/inputManager.test.ts`

**Step 1: Write the failing test**

```ts
import { describe, expect, it } from "vitest";
import { isArrowKey } from "../../src/game/runtime/InputManager";

describe("isArrowKey", () => {
  it("accepts arrow keys only", () => {
    expect(isArrowKey("ArrowUp")).toBe(true);
    expect(isArrowKey("a")).toBe(false);
  });
});
```

**Step 2: Run test to verify it fails**

Run: `npm test -- tests/unit/inputManager.test.ts`
Expected: FAIL.

**Step 3: Write minimal implementation**

```ts
export function isArrowKey(k: string): boolean {
  return k === "ArrowUp" || k === "ArrowDown" || k === "ArrowLeft" || k === "ArrowRight";
}
```

**Step 4: Run test to verify it passes**

Run: `npm test -- tests/unit/inputManager.test.ts`
Expected: PASS.

**Step 5: Commit**

```bash
git add src/game/GameApp.ts src/game/runtime/GameLoop.ts src/game/runtime/InputManager.ts tests/unit/inputManager.test.ts
git commit -m "feat: integrate loop and keyboard input"
```

### Task 6: Canvas UI, HUD, And Result Panel

**Files:**
- Create: `src/game/render/renderScene.ts`
- Create: `src/game/render/renderHud.ts`
- Create: `src/game/render/renderResult.ts`
- Modify: `src/game/GameApp.ts`
- Test: `tests/e2e/ui-smoke.spec.ts`

**Step 1: Write the failing test**

```ts
import { test, expect } from "@playwright/test";

test("shows game canvas and hud", async ({ page }) => {
  await page.goto("http://localhost:5173");
  await expect(page.locator("canvas#game")).toBeVisible();
  await expect(page.locator("[data-testid='hud']")).toBeVisible();
});
```

**Step 2: Run test to verify it fails**

Run: `npx playwright test tests/e2e/ui-smoke.spec.ts`
Expected: FAIL because HUD markers not rendered yet.

**Step 3: Write minimal implementation**

```ts
// Ensure DOM overlays include HUD container:
// <div data-testid="hud">Score: ... Combo: ... Life: ...</div>
```

**Step 4: Run test to verify it passes**

Run: `npx playwright test tests/e2e/ui-smoke.spec.ts`
Expected: PASS.

**Step 5: Commit**

```bash
git add src/game/render/renderScene.ts src/game/render/renderHud.ts src/game/render/renderResult.ts src/game/GameApp.ts tests/e2e/ui-smoke.spec.ts
git commit -m "feat: add canvas scene hud and result panel"
```

### Task 7: Pause/Resume, Local Best Score, And Final Verification

**Files:**
- Create: `src/game/runtime/pause.ts`
- Create: `src/game/storage/bestScore.ts`
- Test: `tests/unit/bestScore.test.ts`
- Test: `tests/e2e/pause-resume.spec.ts`
- Modify: `src/game/GameApp.ts`
- Modify: `README.md`

**Step 1: Write the failing test**

```ts
import { describe, expect, it } from "vitest";
import { saveBest, loadBest } from "../../src/game/storage/bestScore";

describe("best score", () => {
  it("stores and loads best score", () => {
    saveBest(1234);
    expect(loadBest()).toBe(1234);
  });
});
```

**Step 2: Run test to verify it fails**

Run: `npm test -- tests/unit/bestScore.test.ts`
Expected: FAIL because storage adapter not implemented.

**Step 3: Write minimal implementation**

```ts
const KEY = "key-hop-best";

export function saveBest(v: number): void {
  try {
    localStorage.setItem(KEY, String(v));
  } catch {}
}

export function loadBest(): number {
  try {
    return Number(localStorage.getItem(KEY) ?? 0) || 0;
  } catch {
    return 0;
  }
}
```

**Step 4: Run test to verify it passes**

Run:
- `npm test`
- `npx playwright test`
- `npm run build`
Expected: All PASS.

**Step 5: Commit**

```bash
git add src/game/runtime/pause.ts src/game/storage/bestScore.ts src/game/GameApp.ts tests/unit/bestScore.test.ts tests/e2e/pause-resume.spec.ts README.md
git commit -m "feat: add pause resume and local best-score persistence"
```
