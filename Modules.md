# Website

It's a website and it shows the statistics. Not much to explain here.

# Discord bot

## Commands

* Stats

Calculates special fields for all players.

* top <type> <amount>

Shows the top players for a specific field. You can reverse the ordering by using the command alias low instead of top

top list will output a list of all fields that can be sorted against.

* Lookup <steamID>

Lookup a players stats by steam ID, you can use any format you wish.

# Historical data

Stores a snapshot of current data into a separate table. This allows the application to display data over time on the website in charts.
Please note that if you have a very large and active server this module can store a lot of data. Consider lowering the time data is saved for or collecting data less frequently.

## Configuration

* "enabled": true,

   Controls whether this module is enabled or not.. duh :)

* "intervalCron": "0 0 * * *",

   The interval between data collection is done in [cron format](https://en.wikipedia.org/wiki/Cron). The above configuration will run once a day, at midnight. You can configure this to your own liking (for example, `0 */12 * * *` will run twice a day)

* "keepDataForMs": 2678400000,

   How long to keep data. This value is expressed in milliseconds so get your calculators ready

* "tableName": "historicalData"

   The table where historical data will be saved. If it does not exist yet, it will be created (assuming the DB user has the correct permissions)