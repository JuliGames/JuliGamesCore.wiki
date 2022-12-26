# Getting Started: Setup JuliGamesCore

**First things first: If you should encounter any issues while setting up the core don't mind contacting me via my [email](mailto://bentzin@tdrstudios.de) or creating an issue in this repository.**

Before you start setting up your core you should make sure that you have a database server (I recommend a [MairaDB Server](https://mariadb.org/documentation/) for this) and a machine to run the core on (obviously)

# Quick Start
If you already have a Hazelcast Cluster running in the local network you using, then make sure that it is not named "Core Cluster" otherwise you might encounter some issues with the execution of the JuliGamesCore

The following instructions will guide you through the process of installing the JuliGamesCore on your existing Network (Velocity and Paper)
The Core does not require a Velocity Server or multiple Paper Servers running, but without them, running a Core would not make a lot of sense.
First, you need to set up the Master. The Master is a standalone application that manages your "Core". If this Application is not running all your Paper and Velocity Servers will freeze and eventually crash. So it is mandatory to ensure the flawless execution of the Master.

## Install & Run Master

1. Place the Master jar archive in a designated folder
2. Execute it
3. Watch out for obvious errors or exceptions. In case you encounter errors within this process, consider opening an Issue here on GitHub

After this, the Master of your Core should run and wait for Paper / Velocity Servers to connect
You may want to start the Master with suggested Arguments (Look out for this suggestion in the Logger Output of the Master)
For further information about them, please check the [Hazelcast Documentation](https://docs.hazelcast.com/hazelcast/5.2/configuration/configuring-with-system-properties).

After this step you should enter the credentials to your MySQL Server into the config/database.properties file.
NOTE: These credentials will be public to every Core Instance running in your Hazelcast Network. Don't assume the credentials are safe and secure. Please make sure that only prohibited access is granted to them. The Account used there should have full Acess to the Tables but does not need access to create users or change passwords. In the case that this is required you will be informed about it by the Core Plugins.

**After a change in the Configuration you need to restart the Master or reload the config**

## Setup PaperCore



