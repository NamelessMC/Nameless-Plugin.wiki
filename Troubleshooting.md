## Malformed json
Errors:
* `MalformedJsonException`
* `JsonSyntaxException`
* `Use JsonReader.setLenient(true) to accept malformed JSON`
* `Not a JSON Object: null`

Possible solutions and tips:
* The plugin only works on pr9. No other NamelessMC version is supported.
* Make sure you're using the v2 plugin, which can be downloaded here: [stable](https://www.spigotmc.org/resources/nameless-plugin-for-v2.59032) or [beta](https://ci.derkad.es/job/Nameless%20Plugin/)
* Make sure the API is enabled in StaffCP > Configuration > API
* Make sure to update the endpoints as explained in the [installation instructions](https://www.spigotmc.org/resources/nameless-plugin-for-v2.59032/).
* The API URL should be in this format: `http(s)://yoursite.com/index.php?route=/api/v2/API_KEY`.
* `http(s)` means `http` or `https`, do not enter `http(s)`
* Make sure the URL does not redirect. For example, if your website uses `https://` it is very important that the API URL uses `https://` not `http://`
* Go to the address in your browser. Does it work? If it says "invalid api method" somewhere it **works** (invalid API method IS \***NOT**\* AN ERROR).
* Does the plugin error contain "response code 301" (or 302 or 303)? Change http:// to https:// in your API url
* Are you using free webhosting? Don't, they block access to stuff like this. Switch to [named hosting](https://namedhosting.com) (with FTP) or [namelesshosting](https://namelesshosting.com) (no FTP) instead.
* Are you using CloudFlare? Either use the non-CloudFlare webserver address in config.yml, or find a way to exempt plugin requests from CloudFlare checks. [This CloudFlare support page](https://support.cloudflare.com/hc/en-us/articles/200504045-Using-CloudFlare-with-your-API) may help. [Example by KentuckyFriedData in discord](https://cdn.discordapp.com/attachments/471036966276825098/678630234685177865/unknown.png)
* Restart your server

## API error 20 with report command
Update to plugin version 1.1.2 and make sure to update the endpoints files again.

## API error 25 every 10 seconds
[Group sync is broken (website bug)](https://github.com/NamelessMC/Nameless/issues/2036)