# The API
In this section, you will learn what API of the Core on Paper / Velocity (and theoretically on the Master) to use and what the different modules are.

## General preparation

### Prepare your environment
The API and Core are developed for _OpenJDK-17_ (17.0.2 to be precise). It is highly suggested to use the same JDK if possible.
Important to know that the Core is designed for use with [Adventure](https://docs.adventure.kyori.net/) and Paper 1.18.2 all other versions are not officially supported!
If you want to write an Addon (Plugin) accessible overall the complete Core then you can use the pure API otherwise you should use the suggested API for your platform. You will find further information below.

## The APIs
In the following, I want to show you the differences between the APIs and when to use which API. All of the APIs are accessible (currently) via the [Public JuliGames Maven Repository](https://maven.juligames.net/#/).
_All entries below are for version 1.3 - if you want a different version you just need to change the <version> tag_
```xml
<repository>
  <id>juligames-juligames</id>
  <name>Juligames Maven</name>
  <url>https://maven.juligames.net/juligames</url>
</repository>
```

### "Normal" APIs

#### Pure API
```xml
<dependency>
  <groupId>net.juligames.core</groupId>
  <artifactId>API</artifactId>
  <version>1.3</version>
</dependency>
```
The Pure API can be used over all the complete Core and API. Projects written with this API will run on all platforms.

#### HazelAPI
```xml
<dependency>
  <groupId>net.juligames.core</groupId>
  <artifactId>HazelAPI</artifactId>
  <version>1.3</version>
</dependency>
```
The HazelAPI is basically the same as the pure API with the difference that you can Acess internal Hazelcast Distributed Object Features and custom Topics. For further information look at the Page about using the HazelAPI!

#### PaperAPI
```xml
<dependency>
  <groupId>net.juligames.core</groupId>
  <artifactId>PaperAPI</artifactId>
  <version>1.3</version>
</dependency>
```
The PaperAPI is dedicated for use on a PaperCore and should only be used on a PaperCore otherwise you will encounter severe issues.

#### VelocityAPI
```xml
<dependency>
  <groupId>net.juligames.core</groupId>
  <artifactId>VelocityAPI</artifactId>
  <version>1.3</version>
</dependency>
```
The VelocityAPI is dedicated for use on VelocityCore and should only be used on a VelocityCore otherwise you will encounter severe issues.

### Special APIs

#### AdventureAPI
```xml
<dependency>
  <groupId>net.juligames.core</groupId>
  <artifactId>AdventureAPI</artifactId>
  <version>1.3</version>
</dependency>
```
The AdventureAPI is used to manually work with MiniMessages and Adventure Components.
The AdventureAPI is only compatible with Paper / Velocity (at least automatically). You don't need to depend on this manually if you are using PaperAPI or VelocityAPI

#### MiniGameAPI
```xml
<dependency>
  <groupId>net.juligames.core</groupId>
  <artifactId>MiniGameAPI</artifactId>
  <version>1.3</version>
</dependency>
```
This API is special because it does not depend on a "MiniGameCore". This can be used to build your custom MiniGames on a PaperCore with [TimoCloud](https://timo.cloud) - [TimoCloud on GitHub](https://github.com/TimoCloud/TimoCloud)
For further information on how to build your own MiniGame with the MiniGameAPI please check out the designated page.

### The Cores
It is possible to not import the APIs but the Cores. If you do that you import the implementation of your API. This allows you to access a variety of additional (internal, unstable, and undocumented) features of the Cores. There is a similar method to the `API.get()` method for the Core: `Core.getInstance()`. You can access **all** features of the API via the Core.

#### Pure Core
```xml
<dependency>
  <groupId>net.juligames.core</groupId>
  <artifactId>Core</artifactId>
  <version>1.3</version>
</dependency>
```
This is the pure Hazelcast Implementation of the API (HazelAPI)

#### PaperCore
```xml
<dependency>
  <groupId>net.juligames.core</groupId>
  <artifactId>PaperCore</artifactId>
  <version>1.3</version>
</dependency>
```
This is the Paper Plugin that runs on your Paper Servers

#### VelocityCore
```xml
<dependency>
  <groupId>net.juligames.core</groupId>
  <artifactId>VelocityCore</artifactId>
  <version>1.3</version>
</dependency>
```
This is the Velocity Plugin that runs on your Velocity Servers

#### AdventureCore
```xml
<dependency>
  <groupId>net.juligames.core</groupId>
  <artifactId>AdventureCore</artifactId>
  <version>1.3</version>
</dependency>
```
This is the implementation of the AdventureAPI. This is used by the PaperCore and the VelocityCore

#### JuliGamesCore
**Attention**: There is a Module that is called "JuliGamesCore". This Module is only the parent module for all others, there is no reason you would need to import this.
> The Same thing applies to a Module called "Master". The Master does not have an API you can use. The only reason you would need to import this would be if you want to use a custom launcher to run the Master. But in this case you might just want to clone / fork this repository


