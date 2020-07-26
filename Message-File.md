```yml

message:
  nopermission: "&cSorry, you dont have permission to do this."
  prefix: "&6[Lobby] "
  lobby:
    denied: "&cYou can't execute commands here."
    tp: "&aYou has been teleport to the lobby."
    error: "&cThere isnt any lobbys yet."
    create: "&aLobby added correctly."
    islobby: "&cThis server is also a lobby"
    already: "&cYou are connected to the lobby."
    reload: "&aConfig reloaded correctly."
    remove:
      message: " &aLobby deleted correctly."
      arguments: "&cNot enough arguments, use /lobbyremove <lobby>"
      error: "&cThis server is not a lobby"
    waiting: "&aTeleporting to the lobby in %time% seconds."
    cancel: "&cYou've cancel the teleport."
    transport:
      sucess: "&a%target_amount% players of %target% have been teleported to %objetive%"
      equals: "&cYou can use the same lobby"
      error: "&cThe server %server% is not a lobby."
      arguments: "&cUse /lobbytransport <server> <server>"
    list:
      header: "&6&m==================="
      message: "&6%lobby%  - %amount% players"
      footer: "&6====================="
    server:
      sucess: "&aYou joined to the lobby %server%"
      error: "&cThis server is not a lobby"
      arguments: "&cUse /lobbyserver <server>"
    teleport:
      sucess: "&aThe player %player% has been teleport to the lobby: %server%"
      player: "&aYou have been teleport to the lobby by a staff."
      error: "&cThis player is not on the server"
      arguments: "&cUse /lobbytp <player>"
    mode:
      arguments: "&cUse /lobbymode <mode>"
      sucess: "&aTeleport mode change to: %mode%"
    delay:
      message: "&cWait a few seconds to execute this command."


```