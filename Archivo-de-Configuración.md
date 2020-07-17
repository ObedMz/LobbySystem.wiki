```yml
config:
  #Si el valor es true, los usuarios tendrán una cuenta regresiva antes de ser teletransportados a la lobby_
  countdown: true
  #el valor de "time" es el tiempo que demorará el jugador en ser teletransportado, solo si la cuenta regresiva está habilitada_
  time: 3
  #En esta lista puedes agregar los servidores que se deseen usar como lobby_
  lobbys:
  commands:
    lobby:
      #Escribe el comando por defecto que los jugadores usaran para ir a la lobby_
      command: "lobby"
      #Escribe el permiso con el cual los jugadores podrán usar este comando_
      permission: "lobby.use"
      #Puedes agregar en esta lista los aliases que podrán usar los jugadores._
      aliases:
        - "hub"
        - "leave"
      #Aqui puedes agregar la lista de servidores donde los usuarios no podrán usar el commando lobby_
      denied_servers:
```