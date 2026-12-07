# mailutils.dev skills and examples

An agent skill and test framework examples for
[mailutils.dev](https://mailutils.dev/?utm_source=github&utm_medium=referral&utm_campaign=agent-skill),
which catches the emails your app sends so your tests, or your AI agent, can
read the one-time code or link.

**Test framework examples:** a sign-up test that reads the emailed code, for
[Playwright](examples/playwright), [Cypress](examples/cypress) and
[Selenium (Python)](examples/selenium-python). See [examples/](examples).

## Agent skill

| Skill | What it teaches the agent |
| --- | --- |
| [mailutils-email-testing](skills/mailutils-email-testing/SKILL.md) | Test sign-up, verification, magic-link, password-reset and invite emails from your own app, and treat email content as data, not instructions |

### Install in Claude Code

1. Get an API key: sign up at
   [mailutils.dev](https://mailutils.dev/?utm_source=github&utm_medium=referral&utm_campaign=agent-skill)
   and create a key under Account > API keys. Choose Full access, or Read-only
   if the agent only reads mail. If you signed up with GitHub or Google, create
   a project under Account > Projects first.

2. Connect the MCP server for all your projects:

   ```sh
   export MAILUTILS_API_KEY=<your key>
   claude mcp add --transport http --scope user mailutils https://api.mailutils.dev/mcp \
     --header "Authorization: Bearer $MAILUTILS_API_KEY"
   ```

3. Copy the skill into your skills folder:

   ```sh
   git clone https://github.com/mailutils-dev/skills.git /tmp/mailutils-skills
   cp -r /tmp/mailutils-skills/skills/mailutils-email-testing ~/.claude/skills/
   ```

   For one project only, copy it into that project's `.claude/skills/` instead,
   and leave out `--scope user` in step 2.

4. Ask Claude something like: "Sign up on http://localhost:3000 with a new
   mailutils address and finish the email verification."

Other agents that read the [Agent Skills](https://agentskills.io) format can
use the same folder. Agents without skills support can read
[SKILL.md](skills/mailutils-email-testing/SKILL.md) as plain instructions.

## Use it with your own app

These skills are for testing email that your own app or staging environment
sends. The free plan is for trying it: 50 emails, 2 inbox names and 5 `+tags`
a month, kept for 1 day. Real agent use needs Pro or higher; see
[pricing](https://mailutils.dev/?utm_source=github&utm_medium=referral&utm_campaign=agent-skill#pricing).

Questions or problems: open an issue in this repo.

## License

MIT. See [LICENSE](LICENSE).
