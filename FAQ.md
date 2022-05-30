## 1. How to set up permissions:
- Make sure the proxy server is turned off (Bungeecord, not spigot).
- First you must find the **config.yml** file of your bungeecord server **(not the plugin)**, this is located in the server root directory, next to the **bungeecord.jar**
- Find the key `"permissions"` inside the configuration file.

***

![image](https://user-images.githubusercontent.com/48445283/171027948-b2b1cc96-359c-4d3f-9438-afa62b2c5352.png)

- The `"default"` key indicates the permissions that all users will have on the proxy server.
- The proxy administrator permissions will go in the "admin" key.
- Add the `"lobby.use"` node to the **default** and **admin** list, as follows.
- Adds the` "lobby.*"` node to the **admin** list.

_make sure you tab the permissions correctly, they should be aligned._

***

![image](https://user-images.githubusercontent.com/48445283/171029268-4adf3abe-42b1-4c47-b8bf-84d16f8a3d23.png)

- Now you must tell the server that you are an administrator.
- find the `"groups"` key

***

![image](https://user-images.githubusercontent.com/48445283/171028376-f89bf786-f0c9-4210-9046-2cd4b20ba50b.png)
- Then add your name, followed by the group to which you will belong.
- if your nickname is `Jeff` add it as follows.

***

![image](https://user-images.githubusercontent.com/48445283/171028459-e81cb78f-d501-4bbc-89ff-bfb285cd738e.png)
- start the server and enjoy.
