# Third-party skills and agents

Licenses and notices are in `.claude/licenses/`.

| Set | Source | Version | License | Changes made here |
| --- | --- | --- | --- | --- |
| Matt Pocock's skills (38) | https://github.com/mattpocock/skills | `4ae2317` | MIT | None |
| pstack (67 skills, 4 agents) | https://github.com/michael-denyer/pstack-claude | 0.9.130, `d88063f` | MIT | `tdd` and `teach` renamed to `pstack-tdd` and `pstack-teach`, because Matt Pocock's set uses those names. The `pstack:` prefix removed from agent and skill references, and "installed plugin" paths pointed at `.claude/`. The plugin's SessionStart hook is replaced by the "pstack routing" section of `CLAUDE.md`. |
| impeccable (1 skill, 5 agents) | https://github.com/pbakaus/impeccable | 4.13.21, `6e77654` | Apache-2.0 | None. Its optional hooks are not installed. |
