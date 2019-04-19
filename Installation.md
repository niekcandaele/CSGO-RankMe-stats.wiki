You want this bot to be online 24/7 so I **highly** suggest you install this on a server. While you can install it on your local computer, that means the bot will go offline whenever your PC is shut down.


***

No idea how to even get started? Are you scared of the command line? Would you rather I host the application for you? Please consider filling out [this form](https://forms.gle/bUtZrF5ggQEkBXhQA).

***

In this guide, I will assume you are installing this on a Linux server running Ubuntu. The bot will work on other distros or Windows, installation steps will be very similar.

If you do not have a server yet, you can use one of these referral links to get some free credit and support the project :).

* [DigitalOcean - $100 credit](https://m.do.co/c/9053905671f8)
* [Vultr - $50 credit](https://www.vultr.com/?ref=7942157-4F)


# Installing Node.js

You can download Node.js from their [website](https://nodejs.org/en/). To run this bot you will need atleast version V8.x.

```
sudo apt-get update
sudo apt-get install curl python-software-properties
curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -
sudo apt-get install nodejs
```

Now you should check the installed versions of node and npm (the node package manager)

```
node -v
npm -v
```

# Installing the bot

Download the latest release from [Github](https://github.com/niekcandaele/CSGO-RankMe-Discord/releases).

`curl -L https://github.com/niekcandaele/CSGO-RankMe-Discord/archive/v1.0.1.tar.gz | tar zx`
(Check the version number you are downloading in this command)

This command has downloaded the files and extracted them into a new folder, let's enter that folder

`cd CSGO-RankMe-Discord-1.0.1/`

Now, we must install the dependencies. This command may take a minute, do **not** cancel it.

`npm install --only=prod`

# Configuring the bot

This is done via a special `.env` file. Copy the example file to a new file.

`cp .env.example .env`

Let's edit this file. `nano` is the easiest editor to use but feel free to use any other text editor.

`nano .env`

You will see we need database connection details and a discord token.

* MySQL connection data

These details can be the same as what you have configured in the stats plugin.

* Discord Token

To get a discord token, you must create a bot [here](https://discordapp.com/developers/applications/me). I wont go into too much detail in this guide, you can google if you need more info or use [this guide by reactiflux](https://github.com/reactiflux/discord-irc/wiki/Creating-a-discord-bot-&-getting-a-token).

After filling all these config variables, your .env file should look similar to this:


```
MYSQL_DB=CSGO
MYSQL_TABLE=rankme
MYSQL_HOST=192.168.1.100
MYSQL_PASSWORD=secretpassword
MYSQL_USER=stats
DISCORD_TOKEN=NTAxxxxxxMTk3NDIxNTY5.DtA7kA.ZN7FjscdxxxxxxjlntZliOxUo
```

# Running the bot

Let's try running the bot now!

`node src/index.js`


If everything went well, you will see no errors and the bot will come online.

# Auto start after a system reboot & daemonizing

There are many ways to do this. I will show you an example with [PM2](http://pm2.keymetrics.io/)

Install pm2:
`npm i -g pm2`

Start the bot with pm2:
`pm2 start src/index.js`

Now the bot is running in the background. To make sure it will restart after a reboot:
`pm2 startup`

Follow the instructions it gives. This will be different depending on what distro you are using.