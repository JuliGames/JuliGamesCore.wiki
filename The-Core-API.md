# The API
In this section, you will learn how to use the API of the Core on Paper / Velocity (and theoretically on the Master).

## General preparation

### Prepare your environment
The API and Core are developed for _OpenJDK-17_ (17.0.2 to be precise). It is highly suggested to use the same JDK if possible.
Important to know that the Core is designed for use with [Adventure](https://docs.adventure.kyori.net/) and Paper 1.18.2 all other versions are not officially supported!
If you want to write an Addon (Plugin) accessible overall the complete Core then you can use the pure API otherwise you should use the suggested API for your platform. You will find further information below.

### The APIs
In the following, I want to show you the differences between the APIs and when to use which API. All of the APIs are accessible (currently) via the [Public JuliGames Maven Repository](https://maven.juligames.net/#/).
_All entries below are for version 1.0 - if you want a different version you just need to change the <version> tag_
```xml
<repository>
  <id>juligames-juligames</id>
  <name>Juligames Maven</name>
  <url>https://maven.juligames.net/juligames</url>
</repository>
```

#### Pure API
```xml
<dependency>
  <groupId>net.juligames.core</groupId>
  <artifactId>API</artifactId>
  <version>1.0</version>
</dependency>
```
The Pure API can be used over all the complete Core and API. Projects written with this API will run on all platforms.

#### HazelAPI
´´´xml
<dependency>
  <groupId>net.juligames.core</groupId>
  <artifactId>HazelAPI</artifactId>
  <version>1.0</version>
</dependency>
```
The HazelAPI is basically the same as the pure API with the difference that you can Acess internal Hazelcast Distributed Object Features and custom Topics. For further information look at the Page about using the HazelAPI!

#### PaperAPI
´´´xml
<dependency>
  <groupId>net.juligames.core</groupId>
  <artifactId>PaperAPI</artifactId>
  <version>1.0</version>
</dependency>
´´´
The PaperAPI is dedicated for use on a PaperCore and should only be used on a PaperCore otherwise you will encounter severe issues.

#### VelocityAPI
