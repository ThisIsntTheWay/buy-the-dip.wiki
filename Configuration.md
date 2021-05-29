# Configuration overview
* [JSON data](#json-data)
  + [Possible dip modes](#possible-dip-modes)
  + [Explanations](#explanations)

Any and all configuration is done in the file `configuration.json` which needs to be placed in the root folder.  
(Where `bot.py` is)

You will find a file with a similar name `configuration_sample.json` which serves as a template.  
Simply rename the file back to `configuration.json` and make your changes there.

## JSON data
Generally, every configuration parameter must be - at the very least - *present* in the file.  
Otherwise, parsing errors might occur and the bot dies :(

Here's a summary of what everything does (top to bottom):
| **Parameter** 	| **Description** 	| **Value** 	|
|-	|-	|-	|
| `exchanges` 	| Houses all exchanges 	| *Array* 	|
| **>** `*exchange_name*` 	| Options for *exchange_name* 	| *Array* 	|
| **-->** `enabled` 	| Use this exchange 	| `bool` 	|
| **-->** `api_key` 	| API key for this exchange 	| `string` 	|
| **-->** `api_secret` 	| API secret for this exchange 	| `string` 	|
| **-->** `tickers[]` 	| Tickers, specify as `"<asset><quote>"` 	| `string[]` 	|
| **>** `dip_config` 	| Options for dips/When to buy 	| *Array* 	|
| **-->** `timeframe` 	| Timeframe in seconds in which to monitor % change 	| `int` 	|
| **-->** `threshold` 	| Percentage threshold (MUST be positive) 	| `int` 	|
| **-->** `stake` 	| Amount of quote asset to use when buying 	| `int` 	|
| **-->** `mode` 	| How to treat dips 	| `string` 	|
| **-->** `tiers[]` 	| Tiered percentages (MUST be positive)<br>Only used if `mode` is `tiered` 	| `int[]` 	|
| **>** `discord` 	| Options for discord 	| *Array* 	|
| **-->** `enabled` 	| If discord should be enabled or not 	| `bool` 	|
| **-->** `token` 	| Bot token 	| `string` 	|
| **-->** `channel` 	| Channel ID 	| `int` 	|

### Possible dip modes
Three dip modes can be specified:  
- `threshold`
  - The bot will buy if the change in % is below `threshold`.
     Once a buy order was sent, then the bot will no longer buy for the remainder of the current interval.
- `tiered` (not yet implemented)
  - The bot will buy dips in "levels" as specified in `tiers[]`.
     This is useful for dips that continue to get bigger.
- `interval` (not yet implemented)
 - The bot will buy dips in intervals.
   Kind of the same idea as `tiered`, except that `interval` is open-ended.
   
### Explanations
Some things might not be entirely clear, so here's an attempt to clarify them:  
| Item         | Explanation                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `stake`      | The amount of **X** to spend to obtain as much **Y** as possible.<br>> For example: `BTCUSD`, where `X` = USD and `Y` = BTC. <br>  `stake` would now imply the amount of `USD` to spend to get `BTC`.                                                                                                                                                                                                                                                                                     |
| tiers/levels | In `tiered` mode, the bot will buy at % changes that are specified in `tiers[]`.<br>For example: If `tiers[]` is `[10, 15, 20]`, then the bot will employ the following strategy:<br>1. If `BTC` dips by **10%**, then buy.<br>2. If `BTC` dips by another **5%**, meaning **15% in total**, then buy again.<br>3. If `BTC` yet again dips by another **5%**, bringing its **total -% to 20**, then buy again.<br>4. Any further dips will be ignored for the remainder of the timeframe. |
| interval     | In `interval` mode, the bot will buy dips in % intervals.<br>Assuming an interval of **5**, the bot will employ the following strategy:<br>1. If `BTC` dips by **5%**, then buy.<br>2. If `BTC` dips by an additional **5%**, then buy again.<br>3. Repeat until the remainder of the timeframe.                                                                                                                                                                                           |

### **Caution**
`api_key` and `api_secret` are both stored as **plaintext**!  
Plese store this bot somewhere safe with proper ACLs!
