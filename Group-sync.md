Please note that this (and every other part of the plugin) will not work if your server is in offline mode! If your servers are in offline mode for BungeeCord that's fine, as long as you enable bungeecord in spigot.yml, enable IP forwarding in bungeecord and set the bungeecord server to online mode.

## Enable server data sender
The server data sender sends information about the server and online players to the website. That includes ranks, so to sync ranks the server data sender needs to work. In the website control panel, add the spigot server (Integrations > Minecraft > Minecraft Servers). NamelessMC will give the server an ID. Set `server-id` in `config.yml` to this ID.

## Mapping server groups to website groups
In the website control panel (StaffCP > Configuration > API > Group sync), configure which server groups correspond to which website groups. Any groups that you do not add here will not be synced.

### Getting rank names manually (for online players only)
If you are on pr7 you will need to use this method. pr8+ has a simple dropdown for rank names.

1. Enable `api-debug-mode` in `config.yml` and **restart** the server
2. Wait for a server data sender log message to appear in the console
3. Copy the parameters part of the log message (look for `NamelessAPI > Parameters: info=%7B%22`)
4. Paste in here: https://www.urldecoder.org/
5. Now copy paste here: https://jsonformatter.curiousconcept.com/
6. Have a look at the result, you should be able to find the rank names there.