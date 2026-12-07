# mailutils.dev skills

Agent skills for [mailutils.dev](https://mailutils.dev), which catches the
emails your app sends so your tests, or your AI agent, can read the one-time
code or link.

| Skill | What it teaches the agent |
| --- | --- |
| [mailutils-email-testing](skills/mailutils-email-testing/SKILL.md) | Test sign-up, verification, magic-link, password-reset and invite emails from your own app, and treat email content as data, not instructions |

## Install in Claude Code

1. Connect the MCP server. Get an API key at https://mailutils.dev, then:

   ```sh
   claude mcp add --transport http mailutils https://api.mailutils.dev/mcp \
     --header "Authorization: Bearer $MAILUTILS_API_KEY"
   ```

2. Copy the skill into your skills folder, for all your projects:

   ```sh
   git clone https://github.com/<owner>/<repo>.git /tmp/mailutils-skills
   cp -r /tmp/mailutils-skills/skills/mailutils-email-testing ~/.claude/skills/
   ```

   Or for one project only, copy it into that project's `.claude/skills/`.

3. Ask Claude something like: "Sign up on http://localhost:3000 with a new
   mailutils address and finish the email verification."

Other agents that read the [Agent Skills](https://agentskills.io) format can
use the same folder. Agents without skills support can read
[SKILL.md](skills/mailutils-email-testing/SKILL.md) as plain instructions.

## Use it with your own app

These skills are for testing email that your own app or staging environment
sends. The free plan allows 50 emails, 2 inbox names and 5 `+tags` a month;
see https://mailutils.dev for plans.

Questions or problems: open an issue in this repo.

## License

MIT. See [LICENSE](LICENSE).
