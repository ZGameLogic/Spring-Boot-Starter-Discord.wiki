# Getting started

## Requirements

Use Java 25 with Spring Boot 3.5.11 and JDA 6.6.0. The current library version is 6.4.0.

## Add the dependency

```xml
<dependency>
    <groupId>com.zgamelogic</groupId>
    <artifactId>spring-boot-starter-discord</artifactId>
    <version>6.4.0</version>
</dependency>
```

## Configure the bot

Create a Discord application and bot in the [Discord Developer Portal](https://discord.com/developers/), then place its token in `application.properties`:

```properties
discord.token=your-bot-token
```

The available configuration properties are:

```properties
discord.gateway-intents=
discord.cache-flags=
discord.member-cache-policy=
discord.event-passthrough=
```

Gateway intents, cache flags, and the member cache policy use their JDA enum/converter values. When no `JDABuilder` bean is provided, these properties are applied to the default builder.

A custom `JDABuilder` bean can be provided instead. If a `JDABuilder` bean is present, the starter skips applying these properties from the properties file.

## Handle Discord events

Add `@DiscordController` to a Spring controller and use a mapping annotation on a method. The method must accept the JDA event it handles:

```java
import com.zgamelogic.discord.annotations.DiscordController;
import com.zgamelogic.discord.annotations.mappings.ButtonMapping;
import net.dv8tion.jda.api.events.interaction.component.ButtonInteractionEvent;

@DiscordController
public class DiscordListener {
    @ButtonMapping(id = "test_button")
    private void buttonResponse(ButtonInteractionEvent event) {
        event.reply("You pushed my test button!").queue();
    }
}
```

Mapping annotations are available for slash commands, slash-command autocomplete, buttons, string selects, entity selects, modals, message contexts, and generic JDA events.

## Inject the JDA instance

Fields in a `@DiscordController` can be injected with `@Bot` after the bot has logged in:

```java
import com.zgamelogic.discord.annotations.Bot;
import com.zgamelogic.discord.annotations.DiscordController;
import net.dv8tion.jda.api.JDA;

@DiscordController
public class DiscordListener {
    @Bot
    private JDA bot;
}
```

## Register application commands

Beans of type `CommandData`, or `List<CommandData>`, are collected after JDA starts. When at least one command is found, the starter updates the bot's application commands.