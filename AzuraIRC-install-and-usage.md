AzuraIRC plugin for Limnoria Bot

This plugin was made to fetch some info from AzuraCast radio station.
Should be fairly simple to add more API calls if you need it.

1. Install plugin in bot's plugin directory

`git clone https://github.com/br0kenlink/AzuraIRC.git`

`cd AzuraIRC/`

`pip3 -r requirements.txt`

2. Configure plugin with bot on IRC

`@load AzuraIRC`

`@config supybot.plugins.AzuraCast.AzuraAPI https://radioURLhere/api/` - URL to your AzuraCast API, NOT your APIKEY

`@config supybot.plugins.AzuraCast.PublicURL https://radioURLhere/public/` - URL to public pages of your stations

`@reload AzuraIRC`

3. Commands

`@nowplaying` - shows all stations now playing info

`@nowplaying --station >stationname<` - shows now playing info of the station

`@listeners` - shows listeners across all stations

`@listeners --station >stationname<` - shows listeners of the station





