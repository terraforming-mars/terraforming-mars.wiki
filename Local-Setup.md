## Running the web server on Windows or Linux

You can run the game server locally if you have `npm` and `node` v14, and also `git`. To start the game server run these commands:

```
npm install
npm run build
npm run start
```

This will start the web server. Point a browser to http://localhost:8080, to get to the game's home page.

To change a port from 8080, set the environment variable `PORT` in your `.env` file.

```
PORT=9000
```

### Secret ID
Each server has a secret server ID, which an admin can use to access game administration pages like the games overview.

Pointing your web browser to `http://localhost:8080/games-overview?serverId=`_SERVER_ID_ will provide a list of all games available on the server. 

You can either set a value by settimg the environment variable `SERVER_ID`, or instead it will generate one randomly at server startup. Either way, the secret ID is shown in the console at startup.

### Additional Instructions via Operating System

* Windows
  * [Short version](https://docs.google.com/document/d/1r4GlqA6DkrSAtR6MMYmX_nmh6o4igVTqDUUETiJYGt8/edit?usp=sharing).
  * [Detailed version](https://docs.google.com/document/d/1y-QnffzkQtpasBkDAFQwBoqhLmUpVTzRPybtvmbktDQ/edit?usp=sharing).

* Chromebook: Instructions are [here](https://docs.google.com/document/d/1OGyg7i7mmSDfh7pXAwTKskMHrhKtJobnuWt7_NMdn6I/edit)