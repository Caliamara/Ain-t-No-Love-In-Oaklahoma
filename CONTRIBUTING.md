# Contributing to aint no love in oaklahoma

Thanks for helping make the pack better! This repo exists primarily as an **issue tracker**.

## How to file a great bug report
1. Use **New issue → Bug report** and fill every required field.
2. Include exact versions: **Minecraft**, **loader (NeoForge)**, and **Java**.
3. Attach **`latest.log`** and/or the **crash report** (use a Gist/Pastebin link or attach file).
4. Provide **repro steps**: what you did, what you expected, and what happened.

### Triage & priorities
- New issues get the label **needs-triage**.
- Priority levels:
  - **P0-critical**: crashes, data loss.
  - **P1-high**: major breakage (e.g., cannot progress core gameplay).
  - **P2-normal**: standard bugs, balance, compatibility requests.
  - **P3-low**: polish/nice-to-have.
- Issues missing logs/repro may be closed after 7 days of inactivity.

## Feature requests
Use **New issue → Feature request** and explain the “why” (what problem does it solve?) plus any mod suggestions or balance notes.

## Development notes
- Target loader: **NeoForge**.
- Java: 17 (or 21, depending on profile). Keep logs attached for any loader/Java mismatch problems.
- Performance: Please include your typical settings (view distance, shaders) when reporting perf issues.