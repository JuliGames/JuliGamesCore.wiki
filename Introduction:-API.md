# This page will introduce you to the general functions of the API
You should check out [this Page](https://github.com/JuliGames/JuliGamesCore/wiki/The-Core-Modules) before you start developing!

## How to access the API?
```java
API.get()
```
You should not save the API longer than for a method. If the API is not available an ApiException will be thrown!

# Getting Startet PaperAPI

Welcome to my Tutorial on how to use the PaperAPI.
First, you need to import the PaperAPI via Maven:
```xml
<repository>
  <id>juligames-juligames</id>
  <name>Juligames Maven</name>
  <url>https://maven.juligames.net/juligames</url>
</repository>
```
```xml
<dependency>
  <groupId>net.juligames.core</groupId>
  <artifactId>PaperAPI</artifactId>
  <version>1.0</version>
</dependency>
```
For further information check out our [Maven Repository](https://maven.juligames.net/#/juligames/net/juligames/core/PaperAPI)

If you successfully imported the API, you are ready to create your Paper (Bukkit) Plugin as usual. Make sure that you add the following part to your `plugin.yml`
```yml
depend:
  - PaperCore
```
This will ensure that your Plugin is enabled after the PaperCore is ready.

Now you can access the API in your plugin. To visualize this I will give you some example Core that is executed in your `onEnable()` method.
```java
    @Override
    public void onEnable() {
        // Plugin startup logic
        API.get().getAPILogger().info("Welcome to my JuliGamesCore Plugin!");
        MessageApi messageApi = API.get().getMessageApi();
        messageApi.broadcastMessage("key");
    }
```

Now you are able to use the PaperAPI!

## MessageAPI with Paper
The following section will show you how to use the MessageAPI with Paper (PaperMessageRecipeient)

If you want to send a Message with the MessageAPI you need to provide a MessageRecipeint. In case of use on paper, the implementation provided is "PaperMessageRecipent". This Class is available with the PaperAPI.

Example of how to send a message with key "key" to a Player with the UUID: `7ca58747-8073-4aa3-b6bf-14addc9f776b`.
```java
        PaperMessageRecipient paperMessageRecipient = new PaperMessageRecipient(Bukkit.getPlayer("7ca58747-8073-4aa3-b6bf-14addc9f776b"));
        API.get().getMessageApi().sendMessage("key",paperMessageRecipient);
```
Important to notice that the PaperMessageRecipeint#new takes a CommandSender. For further information on how to get and handle a CommandSender please check out the Bukkit documentation. What this means is, that you can use the PaperMessageRecipent for Players, and the Console.

The Console will always display the Messages in the Default Locale (EN_US)


