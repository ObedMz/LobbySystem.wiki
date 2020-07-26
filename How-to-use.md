# How to use LobbySystem

Below you can find a step-by-step guide for this plugin.

## Setting a lobby

If you want to add a lobby, you have to be positioned in the server you want to set as lobby, once in the server, execute the command **/lobbycreate**

You can also add a server manually on the config.yml. Remember that the name of the server must be the same as is in the config of BungeeCord.

```yml
config:
  lobbys:
   - "server"
```

 * If you decide adding a server manually, execute **/lobbyreload** to apply changes or restart the server.

Permission required: `lobby.create`

## Deleting a lobby

If you wan't to delete a server from the lobby's list, you have to execute the `/lobbyremove [server]` command.
Once done, the server will be deleted from config.yml file.

Again, you can also delete a lobby manually in the config.yml file deleting from the list
and executing `/lobbyreload`

Permission required: **lobby.remove**

## Listing servers

If you wanna list your lobbys, and the amount of players online, execute **/lobbylist**

Permission required: **lobby.list**


## Force teleporting users

If you want to teleport all users from a server to a lobby without kicking from network,
LobbySystem has an option for it.

Use: `/lobbytransport [From] [To]`

Where:
* **From** is the server where players are picked.
* **To** is the lobby where players will be transported.

Remember that you can only use servers listed on lobby list. Check your lobbys using `/lobbylist`

Permission required: `lobby.transport`

## /lobby

Users can transport between lobbys.

However, you can customize how they will be transported with LobbySystem.
You can change the permission, the command itself, the aliases, cooldown and delay.
Want to know more about it? Check > [Config File (Spanish)](https://github.com/ObedMz/LobbySystem/wiki/Archivo-de-Configuraci%C3%B3n)

```yml
config:
  commands:
    lobby:
      command: "lobby"
      permission: "lobby.use"
      aliases:
        - "hub"
        - "leave"

```

Remember users must have the permission stablished by yourself on the config file.

## Denied Servers

In case that you require users be unable to execute the /lobby command on a specific server
like the Auth server, this plugin gives you the option to configure which servers you cannot use the lobby command.
To do this you must go to the config.yml of the plugin and in the ** servers_denied ** section add the name of the server to the list.
After that, you can go to the server and run the command ** / lobbyreload **


```yml
config:
  commands:
    lobby:
     denied_servers:
       - "Authserver"

```



## Lobby Reload

Lobby System is a plugin that has functions that by default update the files when you add or remove a lobby when this is executed from the server, however if you want to do it from the configuration file or if you want to change the text and colors of the messages, this plugin
allows you to restart the plugin without having to shutdown the server, only by executing the command ** / lobbyreload **

Note:
*  Requires permission  **lobby.reload**

## Lobby TP
With the command ** / lobbytp (player) ** you can teleport the player to the lobby you are in, if you are not in a lobby the player will be randomly transported to one and then the server will send you a message of what is the lobby that the player have been teleported.


Note:
*  Requires permission **lobby.tp**

## Lobby server
If you need to teleport to a certain lobby, you can do it using the following command: **/lobbyserver (server)**

Note:
*  Requires permission **lobby.server**


## Lobby Mode
Lobby System have 2 modes to teleport the players when they use the lobby command:

### Random
 * If random teleport is enable, the player will be teleport randomly to any of your lobbys on the network.

### LessPlayers
* If this mode is enable, when the player use the lobby command the server can detect which is the lobby with fewest players and teleport the player to it. 


To set any of this modes you can use the command: **/lobbymode (random/lessplayers)**

Note:

* Requires permission **lobby.mode**
