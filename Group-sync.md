Please note that this (and every other part of the plugin) will not work if your server is in offline mode! If your servers are in offline mode for BungeeCord that's fine, as long as you enable bungeecord in spigot.yml, enable IP forwarding in bungeecord and set the bungeecord server to online mode.

## Enable server data sender
The server data sender sends information about the server and online players to the website. That includes ranks, so to sync ranks the server data sender needs to work. In the website control panel, add the spigot server (Integrations > Minecraft > Minecraft Servers). NamelessMC will give the server an ID. Set `server-id` in `config.yml` to this ID.

## Configure which server to use for group sync
Select a group sync server to use in StaffCP > Integrations > Minecraft > Minecraft servers

## Mapping server groups to website groups
In the website control panel (StaffCP > Configuration > API > Group sync), configure which server groups correspond to which website groups. Any groups that you do not add here will not be synced.

## Troubleshooting
https://docs.namelessmc.com/en/integrations/plugin-troubleshooting