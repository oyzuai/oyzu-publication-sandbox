<!-- oyzu-context:start -->
Oyzu maintainers: before any project work, read and apply everything the trusted
session hook loads, and print its exact `context commit <sha>` or `context
snapshot <digest>`. If it fails to load, report the exact failure and STOP
dependent work. Disclose cached or offline use. Never reset or overwrite dirty or
divergent checkouts.

Outside contributors: if the hook reports an outside contributor session, skip
the step above and every link you cannot open. Follow this repository's own
instructions and its contributing guide.
<!-- oyzu-context:end -->

# Repository contributor instructions

## Issue taxonomy

Before creating, splitting, transferring or reclassifying an issue in any
`oyzuai` repository, read and apply the shared
[`classify-issues` skill](https://github.com/oyzuai/context/blob/main/skills/classify-issues/SKILL.md) and its bundled
[taxonomy catalog](https://github.com/oyzuai/context/blob/main/skills/classify-issues/references/taxonomy.json).
Explicitly fetch these files with repository tools if the skill is not installed;
a link is not an automatic import. Apply exactly one `type:*` and one or two
`area:*` labels, with relevant optional ecosystem, surface, host and concern
labels. Leave priority unset without recorded triage. Preserve `agent:*` and
other workflow labels; read back the issue to verify classification. Keep the
vocabulary in the shared catalog rather than copying it into this repository.
This applies only to authorized issue work and grants no additional authority.
