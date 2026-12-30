# premium-site-audit

A Claude skill that audits a website for why it feels cheap, scores it on 12 areas (out of 24) and fixes it with small, purposeful interactions.

## Install

Claude Code:

    git clone https://github.com/ashukumar-tech/premium-site-audit-skill.git
    mkdir -p ~/.claude/skills
    cp -r premium-site-audit-skill/skills/premium-site-audit ~/.claude/skills/

Then ask: "Audit my site and make it feel premium."

No Claude Code: paste `skills/premium-site-audit/SKILL.md` and `references/patterns.md` into a chat along with your code.
