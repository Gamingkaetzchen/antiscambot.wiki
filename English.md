English
What does this bot do?

AntiscamBot is a Discord bot designed to monitor and enforce rules within a Discord server. Specifically, it:

    Detects and deletes messages containing banned words or links.
    Issues a warning and applies a temporary timeout for users violating the rules.
    Allows administrators to configure banned words and links using commands.
    Sends warnings to a designated warning channel.

Features

    Setup Command: Allows administrators to set a role for the bot.
    Add Word Command: Lets admins add new banned words to the list.
    Add Link Command: Lets admins add new banned links to the list.
    Timeout for Violations: If a user sends a message containing a banned word or link, the bot will delete the message and put the user in a timeout for 1 hour.

Steps to Set Up the Bot

    Install Dependencies:
        Ensure that you have Node.js installed.
        Run npm install to install required dependencies (like discord.js).

    Create and Configure config.json:
        Create a file named config.json in the same directory as the bot.
        Add your bot token, client ID, guild ID, and the warning channel ID. Example:

    {
        "botToken": "YOUR_BOT_TOKEN",
        "clientId": "YOUR_CLIENT_ID",
        "guildId": "YOUR_GUILD_ID",
        "warnChannel": "YOUR_WARN_CHANNEL_ID"
    }

    Create the Required JSON Files:
        banned_words.json: A list of banned words (initially an empty array).
        banned_links.json: A list of banned links (initially an empty array).
        hit.json: Keeps track of user violations (initially an empty object).

    Run the Bot:
        Use node bot.js (or the name of your bot script) to run the bot.

    Using Slash Commands:
        /setup: Set up the bot role for permissions.
        /addword: Add a banned word.
        /addlink: Add a banned link.
