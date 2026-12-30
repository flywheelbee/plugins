# Flywheelbee plugins

Connect to [Flywheelbee](https://app.flywheelbee.com) and install marketing and SEO skills with one plugin. The plugin includes the hosted MCP connection.

## Claude Code

```sh
claude plugin marketplace add flywheelbee/plugins
claude plugin install flywheelbee@flywheelbee
```

Start a new session and approve sign-in when prompted. Type `/flywheelbee:` to browse skills or try `/flywheelbee:weekly-marketing-planner`.

## Codex

```sh
codex plugin marketplace add flywheelbee/plugins
codex plugin add flywheelbee@flywheelbee
```

Start a new session, approve sign-in and ask Flywheelbee to list your brands.

## Cursor

Use the [setup guide](https://app.flywheelbee.com/ai?tab=mcp) for your client.

## Updates

In Claude Code, open `/plugin`, choose **Marketplaces**, select **flywheelbee** and enable auto-update. Run `/reload-plugins` to load updated skills in an existing session.

To update manually in Claude Code, run both commands.

```sh
claude plugin marketplace update flywheelbee
claude plugin update flywheelbee@flywheelbee
```

For Codex, run `codex plugin marketplace upgrade flywheelbee` and start a new session. See [published versions](https://github.com/flywheelbee/plugins/releases).

## Existing installations

If you already use the Flywheelbee plugin from a different marketplace source, use the update prompt in [Agent setup](https://app.flywheelbee.com/ai) before switching sources. Avoid adding a second MCP connection.
