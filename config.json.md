The `config.json` file is used to configure your GIchat server, like the IP address and port.

## Options
- name (str): The server's name, this is sent to clients when they join.
- host (str): The server's IP, it is recommended that you keep this as `0.0.0.0`, it refers to a local address that binds to all available interfaces.
- port (int): The port the server runs on, default is `8765`.
- blacklist (bool): Wether the blacklist is enabled or not, the blacklist will replace any words in `blacklist.txt` with `****`. If this is `false`, `blacklist.txt` is ignored.

## Default Config

```json
{
    "name": "GIchat server"
    "host": "0.0.0.0",
    "port": 8765,

    "blacklist": false
}
```