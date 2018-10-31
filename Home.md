![Hello](https://media.giphy.com/media/xUNd9YPkhIBH2yFiN2/giphy.gif)

## Greetings developers/engineers.

> Client-API intents to be simple and predictable. <br/>
> When it comes on memorizing the actions you may repeat.

The API itself is managed through configurations you set during the setup wizard or on your config creation/writing process. The config.php file lives inside the **config/** directory in the root directory of the project itself. The config directory has to be writable at least by service user apache or any other web service.

_In case you want to avoid using the setup wizard you can [hardcode a config.php](https://github.com/albismart/client-api/wiki/Example-config.php) returning an array with a set of configurations._

***

This project currently contains 4 accessible endpoints (classes) which handle your HTTP requests into their respective methods and process the provided payload, returning the results of your actions.

1. [Server info](https://github.com/albismart/client-api/wiki/%5BAPI%5D-Server-info) - _GET: htt<span>p://</span>linuxip/info_
2. [DHCP Provisioning](https://github.com/albismart/client-api/wiki/%5BAPI%5D-DHCP-Provisioning) - _GET: htt<span>p://</span>linuxip/dhcp_
3. [PPPoE Provisioning](https://github.com/albismart/client-api/wiki/%5BAPI%5D-PPPoE-Provisioning) - _GET: htt<span>p://</span>linuxip/pppoe_
4. [SNMP Driver](https://github.com/albismart/client-api/wiki/%5BAPI%5D-SNMP-driver) - _GET: htt<span>p://</span>linuxip/snmp_

At this stage we want to keep things simple and avoid htaccess configurations/confusions to provide the proper way to create API endpoints. As a basic alternative we've created these 4 directories and their index.php files which will be serving your requests. We'll be re-writing the API after pleasant feedback and analysis, using Symfony framework.

***

Each of classes mentioned above have the very first method named **info**, which provides the essential information regarding of the desired API you planing to use.