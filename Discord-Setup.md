### Table of Content:
> * [Installation](#installation)
> * [Bot Setup](#bot-setup)
> * [Plugin Setup](#plugin-setup)

# Introduction
Ever wanted to link Discord to your Minecraft server or your Minecraft server to Discord? Look no further!

With the 'StreamlineCore' Java Minecraft server plugin ([found here](https://www.spigotmc.org/resources/streamline-unlock-your-proxys-core-velocity-bungeecord-spigot-geyser-mc-1-7.83659/)) and one of its modules ([found here](https://www.mediafire.com/folder/fmduksvzxqlcu/modules)) called 'StreamlineDiscord', you can do just that!

# Developer Mode
> Go to the `Advanced` tab and enable `Developer Mode` so you can use the `Copy ID` feature!

![Developer Mode](https://github.com/Streamline-Essentials/StreamlineWiki/blob/main/developer-mode.png)

# Installation
1. If your server is running, stop your server.
2. Put the StreamlineDiscord Module into the `plugins\StreamlineAPI\modules` folder on your server.
3. Restart your server to assure the module loaded properly.
4. Stop your server again.
5. Edit the configurations for the StreamlineDiscord Module to your liking (if you need help, see below).
6. Start your server again.
7. Enjoy the benefits!

# Bot Setup
Create a new application at https://discord.com/developers/applications/ by clicking **New Application**. Choose a name for your bot and click **Create**.
![Create Application](https://github.com/Streamline-Essentials/StreamlineWiki/blob/main/new-application.png)


Under the Settings tab, click **Bot**. Then click **Add Bot** and confirm with **Yes, do it**!
Keep `PUBLIC BOT` unchecked so only you can invite the bot to the server.

![Create Bot](https://github.com/Streamline-Essentials/StreamlineWiki/blob/main/name-it.png)


Copy the `Client ID` from the application's `General Information` page.

![Copy Client Id](https://github.com/Streamline-Essentials/StreamlineWiki/blob/main/application-id.png)


Paste the Client ID after `client_id=` in this link: `https://discord.com/oauth2/authorize?scope=bot&permissions=8&client_id=`.
It now should look like this `https://discord.com/oauth2/authorize?scope=bot&permissions=8&client_id=871403022054477844`.

# Plugin Setup
Open the configuration file which can be found in `plugins/StreamlineAPI/modules/streamline-discord/config.yml`.
Copy the `Token` of the bot from the application page.

Paste the token into the `config.yml` and set bot prefix and action. The action is what the bot is currently doing (will be displayed when the bot is online), it will look like "Playing... **something**" or "Streaming... **something**".
```yml
#### DISCORD BOT ####
bot:
  # Prefix the bot uses. Default: "."
  prefix: '.'
  # Bot token that the bot uses to connect to your Bot Discord App.
  token: "ODcxNDAzMDIyMDU0NDc3ODQ0.YQazTg.s4ClFyjOwXCV4KxNJ059DBHQeqM"
  # Status of your bot. (Only uses "Playing...") Example outcome: Playing... myserver.net
  server-ip: "Whatever"
```

Now create channels for reports, staffchat, player join and leave information, console, guilds, parties and punishments.
Right click on a channel, you should see a **Copy ID** button, press it.

Paste the copied ID into appropriate line. You can use one channel for multiple lines.
```yml
### DISCORD SETTINGS ###
discord:
  ## Text Channels ##
  text-channels:
    # Report channel ID. "report-to-channel" must be set "true".
    reports: "860480752037920768"
    # Staff channel ID. "staffchat-to-minecraft" must be set "true".
    staffchat: "860480161018281994"
    # Bot offline and online message output channel ID. Either "startup-message" or "shutdown-message" should be "true".
    offline-online: "860479538747277315"
    # Bungee player joins channel ID. "player-joins" must be set to "yes" or "staff".
    bungee-joins: "860480596769243176"
    # Bungee player leaves channel ID. "player-leaves" must be set to "yes" or "staff".
    bungee-leaves: "860480596769243176"
    # Bungee main console channel ID.
    console: "860481113067749377"
    # Bungee guilds console channel ID.
    guilds: "860480837229084682"
    # Bungee parties console channel ID.
    parties: "860480837229084682"
    # Bungee mutes channel ID.
    mutes: "872133090183610428"
    # Bungee kicks channel ID.
    kicks: "872133090183610428"
    # Bungee bans channel ID.
    bans: "872133090183610428"
    # Bungee ipbans channel ID.
    ipbans: "872133090183610428"
```
> You can see that `872133090183610428` ID is used for mutes, kicks, bans and IP bans. It'll work perfectly fine.

Now copy ID of the roles. You can do that from server settings in `Roles` tab by right clicking on the role.
We need to copy IDs from staff role and role that will be pinged on report - like support role.

Paste the role ID into appropriate line. You can use one role for multiple lines.
```yml
  ## Roles ##
  roles:
    # Role you want to be pinged when someone does a report. "report-channel-pings" must be set "true".
    reports: "861571777363705856"
    # Role you want to be designated as the "Staff" role. All staff should have this role.
    staff: "861572003407200267"
```

Now the last thing is to put role ID for the bot commands. You can use Player role ID for these: `help, online, report, staffonline` and Staff role ID for `staffchat`. You can also disable the command
```yml
# Command enabled
      enabled: true

# Command disabled
      enabled: false
```