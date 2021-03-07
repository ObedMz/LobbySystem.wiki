```yml

message:
  nopermission: "&cVous ne disposez pas des autorisations nécessaires pour exécuter cette commande."
  prefix: "&6[Lobby] "
  lobby:
    denied: "&cVous ne pouvez pas utiliser cette commande ici."
    tp: "&aVous avez été téléporté dans le lobby avec succès."
    error: "&cIl n'existe pas de lobby."
    create: "&aLobby ajouté avec succès."
    islobby: "&cCe serveur est déjà un lobby."
    already: "&cTu es déjà connecté à ce serveur."
    reload: "&aConfiguration correctement rechargée."
    remove:
      message: " &aLobby supprimé avec succès."
      arguments: "&cLes arguments sont manquants, utilisez /lobbyremove <lobby>"
      error: "&cCe serveur n'existe pas ou n'est pas un lobby."
    waiting: "&aTéléportation vers le lobby dans %time% secondes."
    cancel: "&cVous avez annulé la téléportation."
    transport:
      sucess: "&a%target_amount% joueurs sur %target% ont été téléportés à %objetive%"
      equals: "&cLes serveurs ne peuvent pas être les mêmes."
      error: "&cLe serveur %server% n'est pas un lobby."
      arguments: "&cUtilisez /lobbytransport <server> <server>"
    list:
      header: "&6&m==================="
      message: "&6%lobby%  - %amount% joueurs"
      footer: "&6====================="
    server:
      sucess: "&aVous êtes entré dans le lobby %server%"
      error: "&cCe serveur n'est pas défini comme un lobby."
      arguments: "&cUtilisez /lobbyserver <server>"
    teleport:
      sucess: "&aLe joueur %player% a été téléporté dans le lobby: %server%"
      player: "&aUn administrateur vous a téléporté dans le lobby."
      error: "&cLe joueur n'est pas connecté"
      arguments: "&cUtilisez /lobbytp <joueur>"
    mode:
      arguments: "&cUtilisez /lobbymode <mode>"
      sucess: "&aLe mode de téléportation est devenu: %mode%"
    delay:
      message: "&cAttendez quelques secondes pour exécuter cette commande."
```