Time after time we need to perform checks on the server in order to troubleshoot the root cause of a random problem. Sometimes it is a closed port, memory usage and disk space. 

So during the maintenance of your network it is also crucial to have a third eye focused on your machine status and health.

<img src="http://albismart.com/bullseye.png" align="left" /> Currently this API provides grouped information related your server as about and stats. Considering the static data we've set some rarely changed information in about group as OS, hostname and eth0 network configuration. Meanwhile stats group can be used in real-time graphs and have a bright focus on your machine resources.

In order to obtain your server info assuming you've installed the client-api perform a **GET** request on it via _domain_ or _IP_ to your server following with the directory to **client-api** and **info** directory finally attaching the **[api_key](https://github.com/albismart/client-api/wiki/Example-config.php)** (predefined in config.php) as a **GET** parameter.
Example URL: http://12.45.67.89/client-api/info?api_key=unique-secret-api-key
Returns JSON data as follows:
``
