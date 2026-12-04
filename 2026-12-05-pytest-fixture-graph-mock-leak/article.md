---
title: Test Pollution Is a Graph Problem, Not a Discipline Problem
---

A green test suite proves one thing only: the tests passed in the order they ran. A single unstopped `mock.patch("requests.get").start()` and 2 shared session fixtures are enough to make that order the only one that works. pytest names one of those leaks, but stays silent on the rest. Would your suite pass if you reversed the file order?

## A Green Run Proves One Ordering

When CI turns green, what you have measured is one existence proof: there exists an ordering in which all tests pass. That is a much weaker claim than the one teams assume they bought, which is that each test passes on its own and would pass in any order.

The gap between those two claims has a fixed set of causes, and all of them are shared state. A session-scoped fixture holds one object across the whole run. A module-level cache keeps a stale row. A patched attribute stays patched. An environment variable set in one test is still set in the next. None of these produce an error, and each one changes what a later test sees.

The symptom runs in both directions. A test that fails alone but passes in the suite is the same defect seen from the other side, and it is the reason a single run with `-k` sometimes fails to reproduce a failure you observed in CI. The code did not change. The neighbors did.

## Five Scopes Are a Dependency Graph, Not a Ladder

pytest offers five fixture scopes: function, class, module, package, session. They are usually described as a ladder of lifetimes, which hides the part that matters. The useful model is a directed graph in which each fixture node points at the fixtures it requests, and the edge direction carries a hard rule. According to that rule, the narrower scope may request the broader one, and never the reverse.

The rule turns scope into blast radius, and the arithmetic is blunt: 1 test for a function-scoped fixture, the whole run for a session-scoped one. When a session fixture touches a global, the damage radius is the entire suite, not the test that asked for it.

Two edge types hide in most conftest chains. The first is the override: a conftest in a deeper directory redefines a fixture by name, so `api_client` in `tests/unit/` silently replaces `api_client` from the repo root for that subtree while the root version keeps serving the rest. The second is `autouse=True`, which adds an edge nobody wrote down, because the fixture is injected without appearing in any test signature. On a static graph both edges are visible. In a traceback both are invisible.

## The Leak With No Traceback

Most conftest chains eventually grow a mock that was started and never stopped. `mock.patch` supports two shapes: a context manager, which always stops, and `start()`, which hands you the patcher and requires a matching `stop()`. The second shape has no cleanup guarantee. If nothing calls `stop()`, the target stays replaced for the rest of the interpreter session.

The consequence is quiet and specific. A test written to assert a real timeout now runs against a `MagicMock` and passes for the wrong reason. A retry loop never loops. A clock stops advancing. Ordering decides the result, so the same commit passes on a laptop and fails on a CI worker whose file collection order differs.

Detection is cheap if you read the module statically: find patchers created with `start()`, look for `stop()` on the same object, and check whether the fixture body is a generator whose `yield` sits inside an active patch. The analyzer reports a leak finding, and separately a count of patches held open across `yield`. For instance, the first worked case below produces both numbers from the same fixture.

Those are two different defects. The missing call is a bug. The patch across `yield` is a decision worth a second look. One safety net is worth knowing even if you never run the analyzer: `mock.patch.stopall()` deactivates each patch that was started and never stopped. Called from a session-scoped autouse fixture's teardown, it converts a suite-wide bleed into a contained one. It is a fence, not a diagnosis.

## ScopeMismatch Is the Only Leak pytest Names

Of all the failure modes here, exactly one comes with a named error. pytest raises `ScopeMismatch` when a fixture requests something narrower than itself, for example a session-scoped fixture that asks for a function-scoped one. The message is good, and it arrives at collection time.

The rest stays silent. Consider `monkeypatch`, the built-in fixture that temporarily patches attributes. It is function-scoped by design. Put it in a module-scoped fixture and pytest complains about scope, which is the one case where the guardrail works. The underlying intent, patching something broadly for a group of tests, is legal if you reach for `mock.patch` instead, and then nothing complains at all. The error you get is the lucky path. The configurations that leak are the ones pytest accepts.

## A Patch Held Open Across yield Is Legal, and Still Worth Flagging

Not all broad patches are bugs. A session fixture that wraps `with mock.patch("time.time", ...)` around its `yield` is correct code: the patch is entered before the tests and stopped at teardown, and the target is restored at the end of the session.

It still changes the world for each test in that session. Anything that reads the clock sees the frozen value, including code you forgot existed. So the right response is a warning, not an error, plus a written reason next to it. The analyzer's own worked case makes that call: 2 fixtures, 0 dependency edges, 0 errors, and 1 warning for the patch across `yield`. Treat the warning as a prompt for a line in the fixture docstring, not as a defect to silence.

## One Chain, Five Fixtures, Four Edges

A two-level conftest chain shows how the defects stack. The root `conftest.py` defines three fixtures: `db_engine`, a clean session fixture; `patched_auth`, which calls `start()` on a patcher and never stops it; and `api_client`. A nested `tests/unit/conftest.py` overrides `api_client` and adds `fake_auth`, a module-scoped fixture that reaches for `monkeypatch`.

Read that chain and four separate problems appear. The override means two different `api_client` objects exist in the same run. The module-scoped fixture requesting a function-scoped builtin is a `ScopeMismatch`. The unstopped patcher bleeds into each later test. And the intent behind `fake_auth` is a broad patch that would have leaked if pytest had not rejected it.

The tool reported a six-number profile for that case: 5 fixtures, 4 edges, 2 errors, 1 override, 1 leak finding, 1 monkeypatch leak. Six numbers, one pass, no test execution, no benchmark and no profiler. Those numbers are the data a reviewer is missing, because looking at the diff tells you nothing about an edge between two fixtures in different directories.

## What a Static Graph Cannot See

Here is the honest boundary. Static analysis of a conftest chain reads what is written, and a pytest run does a great deal that is not written down.

<ul><li>Fixtures resolved at runtime through `request.getfixturevalue` stay invisible until the test executes.</li><li>Fixtures injected by plugins, such as event loops and database harnesses, never appear in your conftest.</li><li>Patches started inside a test body, or inside a helper the test calls, sit outside the fixture graph.</li><li>Module-level side effects at import time, including env vars and global caches, produce no edge at all.</li><li>Subprocesses, sockets, database rows and files escape the analysis entirely.</li><li>Parallel workers change the answer, because each worker gets a subset of tests and the pollution pattern shifts with the split.</li></ul>

None of that makes the graph useless. It makes it a map of the part you control, which is the part you can fix. The gap shrinks when fixtures are the only place that mutates shared state, and that is a design rule worth adopting precisely because it moves behavior into the readable layer.

## The Question Before the Green Run

Four changes turn this from a report into a habit. Write fixtures as context managers where a resource is involved, so cleanup is structural. Fail CI when the leak count rises, the same way you fail on a new lint rule. Keep session fixtures pure, meaning they build and never patch. And when a broad patch is the right call, put the reason in the fixture docstring so the next reader does not undo it.

You can run the analysis on your own conftest chain at [Elysia Tools](https://elysiatools.com/en/tools/pytest-conftest-fixture-dependency-graph-and-mock-patch-leak-detector), and the two worked cases on that page report the same fixture counts measured above. Explore more tools at [elysiatools.com](https://elysiatools.com/en/tools).

I started this piece believing test pollution was a discipline problem: write tighter fixtures, remember to stop your patches, review harder. I no longer think that. The leak in the case above is one missing `.stop()` in a file nobody re-reads between releases, and it survives review because a green run yields no evidence of it. Discipline cannot see an edge that no one wrote down. A graph can, in one pass. So the question after the next green run is not whether the tests passed, but in what order they had to.
