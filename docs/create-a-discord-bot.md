# Create a Discord bot

This beginner-friendly guide walks through creating a Discord application, inviting its bot to a server, and running one of the starter bots in this repository. You will need a Discord account, a server where you have permission to add apps, and either Node.js or Python installed.

![Illustration of the bot setup flow: create an application, configure its bot, invite it, and run your code.](images/bot-setup-flow.svg)

*Setup flow illustration; Discord's Developer Portal layout may change over time.*

## 1. Create an application and bot user

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) and sign in.
2. Select **New Application**, enter a name, and accept the terms.
3. Open the application's **Bot** page and choose **Add Bot** if Discord prompts you to.
4. On the **Bot** page, use **Reset Token** (or **View Token**, if shown) to create and reveal the bot token. Copy it for the next section.

The token is a password for your bot. Keep it private: do not paste it in chat, commit it, or put it in screenshots. If it is exposed, reset it from the **Bot** page immediately.

## 2. Invite the bot to your server

In the Developer Portal, go to **Installation** (or **OAuth2 → URL Generator** in the current layout) and configure the install link:

1. Select the `bot` scope. If using the URL Generator, also select `applications.commands` to support slash commands.
2. For the starter examples in this repository, grant only the needed bot permissions: **View Channels**, **Send Messages**, and **Read Message History**. Add permissions later only when a feature needs them.
3. Open the generated install URL, choose a server you manage, and authorize the app. You need permission to manage that server.

![Illustration of the minimum OAuth scopes and channel permissions used for this starter bot.](images/bot-invite-settings.svg)

*Permission illustration, not a screenshot of Discord's interface.*

The examples listen for ordinary messages (`!ping` and `!echo`), so enable **Message Content Intent** on the application's **Bot** page under **Privileged Gateway Intents**. Save the change. Without this intent, Discord does not provide message text to the bot.

## 3. Add your token and run the starter

From the repository root, choose **one** starter.

### Node.js (`discord.js`)

Create `nodejs/.env` with the token you copied:

```env
TOKEN=put-your-bot-token-here
```

Then start the bot:

```bash
cd nodejs
npm install
npm start
```

### Python (`discord.py`)

Create `python/.env` with the same format:

```env
TOKEN=put-your-bot-token-here
```

Then install the requirements and start the bot:

```bash
cd python
python -m pip install -r requirements.txt
python bot.py
```

Both starter directories ignore `.env` files so your token is not added to Git by default. Keep it out of source code and public logs.

## 4. Check that it works

When the program starts, it should print that it logged in. In a channel the bot can view, try:

- `!ping` — the bot replies `Pong!`
- `!echo hello` — the bot sends `hello`

If it stays offline, check that the token is correct and that the program is still running. If it is online but does not respond, check **Message Content Intent**, the channel permissions, and that you started only one bot process.

## Hosting your bot 24/7

These services can run a bot as a continuously running worker or virtual server. Approximate entry prices are in USD, before taxes; confirm current rates, resource sizes, and billing rules on each provider's pricing page before signing up.

| Service | Suitable option | Approximate starting price |
| --- | --- | --- |
| [Railway](https://railway.com/pricing) | Hobby plan for a persistent service | About **$5/month minimum**, with usage beyond the included amount billed separately |
| [Render](https://render.com/pricing) | Paid Background Worker | About **$7/month** for a small worker |
| [DigitalOcean](https://www.digitalocean.com/pricing/droplets) | Basic Droplet (a virtual server you manage) | From about **$4/month**; larger Droplets cost more |

Free plans and trials may sleep, have usage limits, or not support always-on workers, so check the details if your bot must stay online continuously. On a virtual server such as a Droplet, install Node.js or Python and configure a process manager or service so the bot restarts if it stops. Add your `TOKEN` through the host's environment-variable or secret settings rather than committing `.env` to your repository.

## Next steps

See the [Node.js starter](../nodejs/index.js) or [Python starter](../python/bot.py) to customize the examples. For production bots, store tokens in your hosting provider's secret manager and grant only the permissions your features need.
