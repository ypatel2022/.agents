# Local modifications

Source: https://github.com/pbakaus/impeccable/tree/b4bff1626c344067788c2679f048a20057c7cc5a
Upstream commit: `b4bff1626c344067788c2679f048a20057c7cc5a`.

- Adapted `.agents/skills/impeccable/reference/polish.md` into `ui-polish/SKILL.md`, named `ui-polish`, with focused metadata and direct project-context setup.
- Added links to the bundled craft-floor and conditional iOS/Android references, replacing the umbrella skill's context-loading step.
- Replaced Impeccable critique-storage commands and snapshot lifecycle instructions with reading a relevant existing critique and reporting resolved or remaining findings.
- Replaced the Impeccable context/hooks QA paragraph with project QA, existing detector feedback, and reporting verification limits.
- Replaced the unavailable `bolder` command recommendation with a separate redesign request.
- Copied the built craft-floor reference, removing only its sentence that assumes the Impeccable design hook is active.
- Copied the built iOS and Android references unchanged into `reference/`.
- Included the upstream Apache LICENSE and NOTICE, supplemented with Impeccable attribution and the full MIT license for the platform guidance. The MIT text is retained from the installed ui-design NOTICE.
- Added Codex UI metadata with a `$ui-polish` invocation. No engine, scripts, hooks, or companion skills are bundled.
