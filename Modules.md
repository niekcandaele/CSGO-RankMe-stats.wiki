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

