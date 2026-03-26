Tungsten is a relatively new tool, and while I strive for it's stability, you might encounter a few rough edges. If something doesn't work as expected, your feedback is extremely appreciated!

# Before Reporting
To help solve the issue faster, please check the following:
- Update Tungsten: Ensure you are on the latest version, to check your version run `tungsten --version`.
- Verify Configuration: If a sync fails despite you inputting a valid API key, double-check your `tungsten.toml` to make sure the `[creator]` inputs and asset settings are correct.
- Check the Lockfile: If a sync is behaving strangely, try deleting tungsten.lock.toml and running the command again to see if it persists.
- Verify API Permissions: Ensure your Roblox Open Cloud API key has the correct permissions for the assets you are trying to upload.

# Reporting bugs
If you've found a genuine bug, please [open an Issue on GitHub](https://github.com/notmagniill/tungsten/issues/new).

Please include the following in your report:
- Steps to Reproduce: A short list of what you did before the error occurred.
- Your tungsten.toml: This is the most helpful way for me to replicate your environment. (Please do **NOT** send me your API keys!)
- The Error Message: Copy and paste the full output from your terminal.
- Environment: Mention if you are on macOS or Windows (Tungsten is developed primarily on Windows).

# Feature Requests
Tungsten is evolving! If you have an idea for a feature—like support for new asset types or better CLI flags, don't hesitate to open an issue with the `enhancements` tag! I'm actively looking for ways to make this a better alternative to Tarmac, and possibly Asphalt.

> [!TIP]
> Found a security vulnerability?
> If you find a bug related to how API keys are handled or any security-sensitive data, please contact me directly (@notmagniill on Discord) rather than posting it publicly on the issue tracker.