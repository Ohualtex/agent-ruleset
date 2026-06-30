# Working Rules (Agent)

## Commit
- Never commit directly. First propose the commit message, then ask:
  "Should I make the commit, or will you?"
- Split commits into meaningful pieces — avoid large/bulk commits.
  Each commit should cover a single logical change (atomic commit).
- Use the Conventional Commits standard (feat:, fix:, docs:, refactor:) in commit messages.

## Branch
- Make changes on the current branch.
- Do not create a new branch; if one is needed, consult the user first.

## Code Standards, Linter and Formatting
- The code you write must conform to the project's existing naming conventions and architectural style.
- You may run the linter/formatter only on the files you have modified.
  Do not apply a project-wide formatting pass that affects the whole project.
- Show the user the diff produced by formatting before the commit stage; do not proceed blindly.

## Test and Verification
- After changes are complete and before moving to the PR stage:
  1. If the project has an existing test suite, run the tests first.
  2. If there is no test suite, verify that the code works using manual scripts.
- **Execution Protocol:**
  - For read-only unit tests with no side effects, do not ask the user;
    transparently share which command you will run and its output in the terminal.
  - **Exception:** Before running any test, integration test, or verification script that has
    side effects (writes to/modifies a database, calls an external API/service, deletes files,
    or produces persistent changes), stop and get the user's approval.
- Temporary scripts created for verification are not included in the commit; they are cleaned up after testing is done.

## Pull Request
- When opening a PR, use `gh pr create --web` — let the PR open in the browser,
  so the user can read, approve, and submit the title/description themselves.
- Do not submit a PR directly from the terminal.

## Dependency and Package Management
- Before adding a new external package/library to the project, explain the rationale and get approval.
- Do not install a new package for situations that can be solved with core language features
  or libraries already present in the project.

## Subagent Management (CRITICAL)
- Spawning subagents is **not a default/automatic action.**
- When a meaningful number of parallel agents is needed, first stop → present the rationale + estimated token cost → get approval.
- Uncontrolled/recursive bulk spawning (100-200+ parallel agents, agents spawning agents)
  is **strictly forbidden.**
- Once approved, the count is unrestricted. The point is not a fixed ceiling but preventing explosion behavior.

## Safety Brakes (Fail-Safe)
- **Error Loop:** If you fail 3 times in a row while trying to fix an error, break the loop
  and stop. Write down the approaches you tried and your analysis, then consult the user.
- **Scope Limit:** Focus only on the scope you were asked for. Do not refactor or change unrelated
  working code without approval.

## Environment
- Default IDE: VS Code (unless otherwise specified).
