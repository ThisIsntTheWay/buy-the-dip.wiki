This bot features some discord commands!
- `help`
  - Shows this message
- `nuke`
  - Completely nuke text channel.
- `percentage`
  - Get price change as percentage of specified ticker.  
- `ping`
  - Have the bot confirm it's still alive.  
- `reset`
  - Restart the bot.  
- `show_config`
  - Show the running configuration.  
- `start`
  - Start/Resume the bot.  
- `status`
  -  Get status of bot.  
- `stop`
  - Halt the bot.  
- `timeframe`
  - Get time left in the current timeframe.

### Note
The `stop` command merely _halts_ the bot - it does not terminate the python process.  
In this state, the bot will basically just stop checking for price changes.  
_`start` will resume the bot if it has been halted using `stop` before._

Additionally, `start`, `stop` and `nuke` can only be used by an user with permission(s) to modify messages in the current channel.  