# Changelog

## 1.0.2 - 2026-11-24

- Restrict course MCP connections to authorized teaching staff and managers, removing student access even for legacy configurations that allowed all users.
- Centralize course access checks, enforce teaching capabilities and course visibility, and retain explicit authorization for course-scoped WRITE tools.
- Harden block configuration decoding and reject unauthorized course or tool requests; expand policy and compatibility tests.
- Simplify the block interface and settings for teacher-only use, update translations and add a plugin icon.
- Lower the declared minimum Moodle version to build 2020110900, update the local_mcp dependency to build 2026112001 and mark the release stable.

**Comparison:** [1.0.1...1.0.2](https://github.com/EduardoKrausME/moodle-block_mcp/compare/1.0.1...1.0.2)

## 1.0.1 - 2026-11-20

- Published the course-scoped Moodle MCP block for user-authorized ChatGPT connections by teachers and optionally students.
- Added enrollment- and capability-aware access policies with explicit tool allowlists and course configuration.
- Included READ tools for course study content, learner tasks and individual grades, with a dependency on `local_mcp`.

**Tagged source:** [1.0.1](https://github.com/EduardoKrausME/moodle-block_mcp/releases/tag/1.0.1)

