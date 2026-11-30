# Vitalik Mode migration

The standalone Vitalik Mode plugin is retired. The `vitalik-mode` skill now
lives in the `agent-modes` plugin of the private
[tailrocks-plugins][plugins] repository. Confirm that your account can read
it before you switch.

## Switch

1. Remove the old plugin:

   ```sh
   claude plugin uninstall tailrocks-vitalik-mode-skills@tailrocks --scope user
   ```

2. If the legacy marketplace `tailrocks/tailrocks-skills` is registered, it
   has the same marketplace name `tailrocks`. Remove that registration:

   ```sh
   claude plugin marketplace remove tailrocks
   ```

3. Add the new marketplace and install the plugin:

   ```sh
   claude plugin marketplace add tailrocks/tailrocks-plugins
   claude plugin install agent-modes@tailrocks
   ```

## Use

- `/agent-modes:vitalik-mode on` turns the mode on.
- `/agent-modes:vitalik-mode status` shows whether it is on.
- `/agent-modes:vitalik-mode off` turns it off.

Only the user can turn the mode on. The plugin is for Claude Code only. There is
no package for other hosts yet.

[plugins]: https://github.com/tailrocks/tailrocks-plugins
