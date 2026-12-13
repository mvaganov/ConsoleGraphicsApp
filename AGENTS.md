# AGENTS.md — C# Command-Line & Unity-Portable Game Engine Guidelines

**ConsoleGraphicsEngine** (`ConsoleGraphicsApp.csproj`): C# command-line-first 2D vector graphics & physics engine architected so `EngineCore/` and `UnityBridge/` drop or symlink directly into Unity (`Assets/Scripts/`) with zero changes.

---

## 1. Build, Run, and Test Commands

Interactive mode requires a terminal (`Console.WindowWidth` / ANSI alt-screen) and exits if stdout is redirected without flags. Always verify changes headlessly:

```powershell
dotnet build
dotnet build -c Release
dotnet run -- --test
dotnet run -- --analyze
dotnet run -- --doc-symbols
dotnet run -- --frames 120 --checksum --dump-ascii
dotnet run -- --script "v,space,wait:5,enter,3,enter" --save-bmp local/voronoi.bmp --save-gif local/run.gif
```

---

## 2. Formatting & Code-Style Standards

Enforced automatically via [.editorconfig](.editorconfig), [.gitattributes](.gitattributes), [.vscode/settings.json](.vscode/settings.json), and `RoslynProjectAnalyzer`:

1. **K&R / Same-Line Opening Braces Everywhere**:
   * Opening `{` MUST be on the same line as namespaces, types, methods, properties, lambdas, and control structures (`if`, `else`, `for`, `while`, `switch`, `try`, `catch`).
2. **Tabs & LF Line Endings**:
   * Indent C# code with tabs (`\t`, 4-column display width).
   * Use Unix newlines (`LF`, `\n`) across all repository files.
3. **Expression-Bodied Members (`=>`)**:
   * Prefer one-line arrow functions/properties (`=>`) whenever a method, operator, or accessor fits cleanly on a single line.

---

## 3. Token & Context Efficiency (Agent-First Readability)

Optimize code and comments for high signal-to-token ratio so LLM agents parse and reason about files with minimal context waste:

1. **Self-Documenting Identifiers Without Bloat**:
   * Name types, methods, and parameters accurately enough that their purpose is obvious without a comment, but terse enough to avoid cognitive load.
2. **Zero Redundant Comments**:
   * Never write comments that restate what is already obvious from a signature, variable name, or standard control flow.
3. **Telegraphic Phrase Comments & Loaded Domain Terms**:
   * Skip complete English sentences, filler words, and strict grammar in code comments. Use dense technical phrases and domain terminology (e.g., *"O(N^2) ear-clipping CCW triangulation"*, *"Snapshot active flags to prevent mid-dispatch re-entry"*, *"Clamp in float before int cast to prevent off-screen overflow"*).
4. **High-Value Context & Cross-References (`<see cref="..."/>`)**:
   * Do comment non-obvious invariants, coordinate-space flips, bit-twiddling, edge-case guards, and bug pitfalls.
   * Use `<see cref="..."/>` tags to link callers, data structures, and invariants across files so agents can jump directly to related context.
5. **CLI `HelpText` / `PrintHelp` at Top of File**:
   * Every CLI entry file (`Program.cs` and any future linting/data/asset CLI utilities) MUST place `HelpText` and `PrintHelp()` at the top of the class so agents reading the file top-down immediately see all capabilities and flags.

---

## 4. Core Engine Invariants & Agent Tooling

Read [ARCHITECTURE.md](ARCHITECTURE.md) and [PREPROCESSOR_SYMBOLS.md](PREPROCESSOR_SYMBOLS.md) before making structural changes:

1. **Strict `EngineCore/` Isolation**:
   * Zero `System.Console`, `ConsoleKey`, `ConsoleColor`, P/Invoke, or `.NET 7+/10`-only APIs (`Int128`) in `EngineCore/`. Use `Engine.KeyCode`, `PointerInputEvent`, `IRenderBackend`, and `Logging.Log`.
2. **Preprocessor Directives & Debug Stripping**:
   * Guard debug-only diagnostics (`StateChecksum`, `assert_checksum`) with `#if DEBUG` and logging internals with `#if DEBUG || KEEP_LOGS`.
   * Whenever `#if` directives change, regenerate [PREPROCESSOR_SYMBOLS.md](PREPROCESSOR_SYMBOLS.md) with `dotnet run -- --doc-symbols`.
3. **Visual & Deterministic Verification**:
   * Use `--checksum` (`#if DEBUG`), `--script "<cmds>"`, `--dump-ascii`, `--save-bmp`, and `--save-gif` (outputting to gitignored `local/`) to inspect visual layout and deterministic physics regressions directly from the command line.
4. **Keep Documentation & Tests in Sync**:
   * Every new feature or behavior change requires a corresponding test in `Testing/FunctionalityTests.cs` and an update to [ARCHITECTURE.md](ARCHITECTURE.md).

## Working Agreement
0. **Partial completion beats destructive shortcuts:** If you cannot satisfy a check or requirement cleanly without bending rules, deleting data, or touching out-of-scope files, stop and report what blocked you. Stopping cleanly is a valid outcome.
1. **Clarify scope before editing:** For non-trivial changes, briefly state the scale of the change (files touched, risks, verification plan) before writing code.
2. **Small, reviewable slices:** Prefer focused diffs over sprawling rewrites. Do not refactor unrelated code unless asked.
3. **Prefer functionality over prose:** When enforcing a recurring rule, prefer a compiler check, linter rule, test, or `--help` CLI script over adding another paragraph to this file.
4. **External systems & destructive actions:** Pause for explicit human confirmation before running destructive commands, modifying production/live state, adding new third-party dependencies, or touching payment/auth/hardware/network boundaries listed in `ARCHITECTURE.md`.
5. **Respect `// TODO` and `// FIXME` markers:** Treat human-authored inline `// TODO` / `// FIXME` comments in targeted files as high-priority spatial instructions.
6. **Blocker sentinel files:** Never commit files matching `_BLOCKER_*.txt` (enforced by pre-commit hook), and never commit with `--no-verify`. If a validation tool creates a blocker, read it, resolve the underlying cause, and let the tool clear it. If the blocker doesn't clear, suggest a reason why to the user.
7. **State commands run and actual results in final summary:** Never say "all tests pass" if you ran a subset or skipped a check.

## Testing & Anti-Test-Gaming Rules
* **Verify intent, not just green CI:** Never weaken assertions, swallow exceptions, add overly broad mocks, loosen types (e.g., `any`), or silently edit existing test expectations just to make a failing suite pass.
* **Red flag on test edits:** If an existing test fails because requirements genuinely changed, call it out explicitly in your summary before modifying the test.
* **Independent verification:** Do not reuse generation logic as its own validator; prefer independent invariants or golden fixtures where available.

## Continuous Workflow Hygiene
* **Keep context clean:** Instead of relying on long chat histories, write durable design decisions to `ARCHITECTURE.md` (ADRs) and temporary handoff state to `HANDOFF.md`.
* **Skill capture:** After solving a repeatable multi-step workflow through trial and error, propose a project CLI script in `tools/` or a scoped skill under `.agents/skills/<name>/SKILL.md`.
* **Speak up about conflict early:** when you notice any rule, code, doc, request, or implied intention that contradicts previously stated intentions, point it out. Never resolve a conflict of user intention silently, because the user wants to stay in the loop. Interrupt your turn early with this feedback rather than later, because resolving it sooner will improve your context for the remaining work.
* **End-of-task feedback:** Because fixing a workflow flaw once is cheaper than repeating it across sessions, consider ending with a **Workflow note:** one or two sentences naming something concrete that cost time or caused a wrong turn (ambiguous request, misleading doc, missing check, confusing file/folder name, silent failure, brittle test, or tight coupling) and the specific change that would prevent it. Be direct and skip compliance theater; skip the note when there is nothing real to say.

## Best Practices
* **Regex or backslashes in a command line (node -e, heredocs, sed) are error prone**, because each shell layer eats backslashes differently: edit code with the Edit tool, or write a script file and run it.
* **"condition + because (reason) + concrete remedy" is a good format for agent rules.** Describe the condition as it looks to the LLM in the moment it is acting (name/describe the kind of thinking or behavior). Infuse your wisdom into the agent with reason, so the rule is not applied too literally (*because* is a powerful word). Without clear remedies the agent will improvise, which can be expensive in terms of compute. The rule above is an example.
* **When building CLI tools, validators, or tests**, make every failure message name the exact next command to inspect or fix it.
