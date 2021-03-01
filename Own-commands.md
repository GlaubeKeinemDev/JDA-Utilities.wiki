To create you own command you have to create a class which extends the [Command](https://github.com/GlaubeKeinemDev/JDA-Utilities/blob/master/src/main/java/de/glaubekeinemdev/discordutilities/commands/core/Command.java) class.

`import de.glaubekeinemdev.discordutilities.commands.core.Command;`
`import net.dv8tion.jda.api.entities.Member;`
`import net.dv8tion.jda.api.entities.Message;`
`import net.dv8tion.jda.api.entities.TextChannel;`

`import java.util.ArrayList;`
`import java.util.List;`

`public class ExampleCommand extends Command {`

    `public ExampleCommand(String[] neededPermissionRoles, List<String> availableChannels) {`
        `super(neededPermissionRoles, availableChannels);`
    `}`

    `@Override`
    `public List<String> alias() {`
        `return new ArrayList<>();`
    `}`

    `@Override`
    `public String commandName() {`
        `return "test";`
    `}`

    `@Override`
    `public String description() {`
        `return "Executes a test command";`
    `}`

    `@Override`
    `public void execute(String[] strings, String s, Member member, TextChannel textChannel, Message message) {`
        `textChannel.sendMessage("You have executed the test command").queue();`
    `}`
`}`