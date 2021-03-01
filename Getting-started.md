To create a discord bot, just create a new instance of the **DiscordBot** class.

You can start to create a bot like this following example:

`        try {`
            `final DiscordBot discordBot = new DiscordBot("MyTokenHere", OnlineStatus.ONLINE);`

            `discordBot.start();`

            `System.out.println("Bot successfully started");`
        `} catch(Exception e) {`
            `e.printStackTrace();`
            `System.out.println("Error while starting the Bot");`
        `}`