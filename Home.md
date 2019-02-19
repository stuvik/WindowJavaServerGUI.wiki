# Welcome to the Rising World Server GUI wiki!
![](https://github.com/stuvik/RisingWorldServerGUI/blob/master/Screen2.png)

At this stage the GUI is a prettied up command line interface.
* Choose the location of the **java.exe** you wish to use (must be less than version 9 as far as I am aware)
* Find the location of the Rising World **server.jar** file - this will auto-populate the **server.properties** file
* Set the amount of RAM to use
* Tick any additional settings you wish to set to override the setting in the **server.properties** file
* Click the _Generate Server Start String_ button to create the start command in the command bar (bottom right)
* Highlight the command bar and press ENTER to start the Rising World server
* The commands listed can be use in the command bar once the server has started

## Development To Do:
* Do something with the **server.properties** file
* Easy Start/Stop of a server
* Plugin handling
* Automated/Scheduled restarting of the server after a certain amount of time (to be restarted every 24 hours)
* Scheduled restart in-game notifications to warn players
* Automated backups of the server world with in-game notifications
* Stored server logs
* Replace TDosCommand with a cross-platform equivalent (necessary for cross-platform)
* Create/Convert to an FMX version
* Application as a service(?)
* Multiple servers(?) - this is a big step as each server becomes instantiated
* Memory/CPU usage statistics(?) - my thoughts would be collecting server process stats
