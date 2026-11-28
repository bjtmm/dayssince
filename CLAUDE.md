# dayssince

Static PWA: `index.html`, `app.js`, `style.css`, `sw.js`, `manifest.webmanifest`. No build step.

## Working mode: plan big, execute cheap

The main session runs on Opus and acts as the planner. Hand mechanical execution to the `haiku-worker` subagent (`.claude/agents/haiku-worker.md`, runs on Haiku).

1. Opus reads the relevant code and decides the approach.
2. For each well-defined chunk (exact files, exact change, how to check it), delegate to `haiku-worker`.
3. Opus reviews the worker's report and the diff before committing.

Do it yourself instead of delegating when the change is a few lines (delegation overhead costs more than it saves), when the task needs judgment or debugging, or when the worker failed on it once already.

Bump the cache version in `sw.js` whenever a cached asset changes, or installed users keep the old version.
