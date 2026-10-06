# AGENTS.md

本檔提供 AI coding agent 在此 repo 工作時的指引。

## 專案

Yong8 以限制滿足問題（constraint satisfaction problem）建構漢字字形，概念來自 iOS Auto Layout／Android ConstraintLayout：把筆劃與部件的幾何關係宣告成限制，交給 [xrSolver](https://github.com/xrloong/xrSolver) 求解。xrSolver 及其求解器插件（`xrsolver-gekko`、`xrsolver-deap`）是從 GitHub release 的 wheel URL 安裝，版本寫死在 `pyproject.toml`，升版時三處（`dependencies`、`optional-dependencies`、`dependency-groups.dev`）要一起改。

## 指令

以 [uv](https://docs.astral.sh/uv/) 管理相依與虛擬環境：

```console
uv sync                                                   # 安裝相依（dev group 含 pytest、injector、gekko 求解器）
uv sync --extra gekko                                     # 或 --extra deap，安裝非線性求解器插件
uv run pytest                                             # 跑全部測試
uv run pytest tests/test/yong8/test_stroke.py             # 跑單一測試檔
uv run pytest tests/test/yong8/test_stroke.py -k <name>   # 跑單一測試
uv run --extra gekko python examples/U5341.py             # 跑範例（畫「十」）
```

注意：pytest 設定 `python_files = "*.py"`，`tests/` 底下**每個** `.py` 都會被當成測試模組收集（包括 `base.py`、`injection.py`）。`pythonpath = ["src"]`，所以測試與範例直接 `import yong8`。

範例檔以 Unicode 碼位命名（`examples/U4E00.py` 一、`U4E28.py` 丨、`U5341.py` 十、`U571F.py` 土、`U58EB.py` 士）。

## 架構

原始碼在 `src/yong8/`。核心是一組「constraint shape」階層，每個 shape 各自把變數、限制、目標函式貢獻給共用的 xrsolver `Problem`：

- **`shape.py`** — `ConstraintShape`（抽象基底）定義建構問題的協定：`appendVariablesTo`／`appendConstraintsTo`／`appendObjectivesTo` 組成 `appendSelfProblemTo`，再加上 `appendChildrenProblemTo` 由 `appendProblemTo`／`generateProblem` 串起來。`addCompoundConstraint` 掛上跨 shape 的限制。往下依序是 `ConstraintRegion` → `ConstraintBoundaryShape`（邊界變數：left/top/right/bottom/width/height/center）→ `ConstraintPath`（起訖點、`PathParams` 方向／權重參數）。每個 shape 有 UUID，`resolve(uuid)` 會遞迴往子節點查找。
- **`segment.py` → `stroke.py` → `component.py` → `glyph.py`** — 組合階層。segment 分直線（`BaseConstraintBeelineSegment`）與二次曲線（`BaseConstraintQCurveSegment`），共同父類 `AbsConstraintSegment` 以候選點計算 min/max 邊界；stroke 是 segment 序列；component 含 strokes；glyph 含 components。父節點實作 `appendChildrenProblemTo` 合併子節點的問題。
- **`constraint.py`** — 跨 shape 的 `CompoundConstraint`：
  - `SegmentIntersectionConstraint`：兩段 segment 相交，以 `IntersectionPos` 決定 `t1`／`t2` 的上下界，並透過 `.intersections` 暴露 `(t1, t2)` 讓呼叫端再加限制。
  - `BoundaryConstraint`：把 shape 限制在給定框內。
  - `SymmetricConstraint`：shape 在 host 內左右／上下對稱。
- **`factory.py`** — `SegmentFactory`（`generateBeelineSegment_<dx><dy>`，方向碼 `N`/`0`/`P` 表負／零／正）、`StrokeFactory`、`ComponentFactory`、`GlyphFactory`。`StrokeFactory` 的方法以中文筆劃名命名（`橫`、`豎`、`橫折鉤`……），由有方向的 segment 組成筆劃。
- **`drawing.py`** — 繪製策略（畫布大小、邊界）。

變數由 `generateVariable(prefix, name, lb, ub)` 透過 xrsolver 的 `V` 建立，命名為 `<prefix>.<name>`，prefix 由 shape 類型與 UUID 衍生。

典型流程（見 `examples/U5341.py`）：用 `StrokeFactory` 產生筆劃 → `ComponentFactory.generateComponent` 組成部件 → `addCompoundConstraint` 加交點／邊界限制 → `generateProblem()` → 視需要對暴露的變數（如交點的 `t1`、`t2`）`appendConstraint` → 用 xrsolver 求解器（如 `xrsolver.solver.gekko.Solver`）`solveProblem` → `dump()` 輸出結果。

測試（`tests/test/yong8/`）用 `injector` 做相依注入：`base.py` 的 `BaseTestCase.getInjector()` 綁定 gekko `Solver`（key 為 `GlyphSolver`）、繪製策略與 factory（見 `injection.py`）。

## 慣例

- 縮排用 tab；識別字（例如筆劃類型的 factory 方法）可為中文，兩者都要維持。
- 註解與文件為中英雙語。
- Commit message 慣例：測試相關加 `[Test]` 前綴、相依升版加 `[Deps]` 前綴，其餘為英文祈使句首字大寫（例：`Derive t1/t2 bounds from ...`）。
