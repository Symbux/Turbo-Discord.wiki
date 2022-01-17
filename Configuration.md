This page will cover all configuration options including setting up the bot in the Discord developer area, alongside setting up SSO (OAuth2).

<br>

---

<br>

## Settings / Options

Below is the explanation for all settings available with an example.

### Options Detailed

| Option | Description | Required |
|--------|-------------|:--------:|
| `bot.*` | All bot related settings, only use if you need a bot. | ❌ |
| `bot.token` | This is the token taken from the discord bot page. | ✔️ |
| `bot.intents` | The intents section allows you to launch your bot with the intention of accessing certain data, turbo-discord re-exports the intents data from discord.js, and from there you can decide on the data you need, we would say to be aware of what intents you define, as some bots may cross issues if certain options are not defined. | ❌ |
| `bot.activities` | This is an array of activities that the bot will cycle through based on the interval, default: 5 mins. | ❌ |
| `bot.interval` | This is the interval in seconds for the bot to update the activity. | ❌ |
| `oauth.*` | This is the oAuth2 settings, only setup if you are going to use SSO. | ❌ |
| `oauth.id` | This is the client ID taken from the discord oAuth2 page. | ✔️ |
| `oauth.baseUrl` | This is the base URL for the oAuth2, used for redirects, use alt URLs for development and production. | ✔️ |
| `oauth.scopes` | An array of scopes your bot should request when making the oAuth2 request for the user. | ✔️ |
| `oauth.secret` | This is the client secret from the discord oAuth2 page. | ✔️ |

> Note that the if the oauth section is omitted the other 3 properties are not required, but if it is included, then they are all required.

> Note that the interval is set in minutes, discord will rate-limit you if you try and change the activity too often.

<br>

### Example

```typescript
import DiscordPlugin, { Intents } from '@symbux/turbo-discord';

engine.use(new DiscordPlugin({
	bot: {
		token: String(process.env.BOT_TOKEN),
		interval: 5,
		intents: [
			Intents.FLAGS.GUILDS,
			Intents.FLAGS.GUILD_MEMBERS,
		],
		activities: [
			{ type: 'WATCHING', text: 'the server.' },
			{ type: 'WATCHING', text: 'the economy.' },
			{ type: 'WATCHING', text: 'the farms.' },
			{ type: 'WATCHING', text: 'the factions.' },
		],
	},
	oauth: {
		id: String(process.env.CLIENT_ID),
		baseUrl: 'http://localhost:5500/auth',
		scopes: ['identify', 'guilds', 'email', 'connections'],
		secret: String(process.env.CLIENT_SECRET),
	},
}));
```

<br>

---

<br>

## Plugin setup

To setup the plugin with the engine, you will need to import the plugin (the default export from the plugin) and then call the `use` method on the engine with the plugin and it's options, just like the HTTP and WS built-in plugins, but it's worth noting if you are planning to use SSO (OAuth2) then you will need to enable the HTTP plugin as well, due to needing to make the requests and for the user to access your website, do remember that SSO is only needed if you want the user to login to your website with their Discord account.

> Make sure to follow Discord's terms of service when using SSO.

<br>

---

<br>

## Discord Bot Setup

The below will guide you in setting up a standard bot, alongside SSO (OAuth2).
### Creating a bot

To create a bot, you need to create a Discord application, follow the below to complete this:

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications).

> You may need to accept terms if you haven't already or this is your first time creating a bot.

2. Click on the "New Application" button and give your application a name and click "Create".

> This name does not represent the bot in Discord, but it does dictate the name seen when using SSO (OAuth2) alongside the description will show when viewing the bots profile in your discord server.

3. From here you can describe your application, if you plan to use SSO (OAuth2), we suggest filling in the first 3 fields, "Name", "Description" and "Tags", lastly give your bot a nice icon (or you can do so later).

> Note that the name and icon here are used for SSO only.

4. Select "Bot" in the sidebar (under the "Settings" area), and then click "Add Bot" button and accept the confirm prompt.

> This will simply create a bot and attach it to the application, it's worth noting a bot and SSO can be done in the same application or you can use different ones if preferred.

5. Now you will see a new section of that page, we suggest giving your bot a name and icon, this is what will show in your discord server, additionally take note of your Token.

> Remember never to commit your Token to a public repository, it's a secret.

6. On the same page there are some options that you will need to toggle, we suggest to enable all priviliged intents, now if you're _sure_ you won't need them then feel free to not to include them.

> The plugin does not assume access to the intents currently, but this may change in the future as we push out more updates.

<br>

### Setting up SSO (OAuth2)

The below will guide you through setting up oAuth2.

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications).

> **Complete** steps **1 to 3** from the _Creating a bot_ section first.

2. Once you're on your application page, go to the "OAuth2" section in the sidebar.

> By default this should take you to the general area.

3. Once you're in the General area, you can see some more information about your bot, including the bot's client ID, and client secret.

> Note down the client ID and client secret, so you can add it to the settings.

4. Here you need to add two redirects, one for your dev environment, and one for your production environment, these are considered as a whitelist of domains, as the actual redirect is given by the plugin when making the request. For example in the development app, my HTTP port is running on 5500, so I do: `http://localhost:5500/auth/discord/accept` now when you are redirected in the browser, it will send you to that URL, so don't worry if that port is not open etc.

> Please be aware, that the `/auth/discord/accept` is a custom path, and is where I have added by discord accept route, this technically could be anything where your code is, it could _even_ be a middleware, so just make sure whatever you put in there is where you will direct the user.

5. Now same goes for production, add your actual URL with path, for example: `https://turbo.app/auth/discord/accept` and you will be ready to go.

> Again pay attention to the routes.