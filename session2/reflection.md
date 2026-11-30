Q1. How do Issues and pull requests together support change control?
An Issue records what needs to change and why, along with how to tell when the work is done. A pull request links the proposed change to that Issue so the team can inspect the work and discuss it before merging. In my repository, Issue #1 describes the traceability note request and PR #2 contains the change linked to it.

Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
The conflict happened because two branches changed the same part of a file, so Git could not decide which version to keep. A team can reduce conflicts by pulling the latest changes before starting work, making smaller changes, and letting teammates know which files they are editing. If a conflict still happens, the team should compare both versions and agree on the correct result.

Q3. What would be lost if people merged straight into main without a pull request?
The team would lose a clear chance to review the changes and discuss problems before they become part of the main version. It would also be harder to see why the change was made and how it relates to an Issue. This could let mistakes reach main and make the project history less useful.