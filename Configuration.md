# Configuration overview

Any and all configuration is done in the file `configuration.json` which needs to be placed in the root folder.  
(Where `bot.py` is)

You will find a file with a similar name `configuration_sample.json` which serves as a template.  
Simply rename the file back to `configuration.json` and make your changes there.

## JSON data
Generally, every configuration parameter must be - at the very least - *present* in the file.  
Otherwise, parsing errors might occurr and the bot dies :(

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
| **-->** `interval` 	| Interval in seconds to monitor % change 	| `int` 	|
| **-->** `threshold` 	| Percentage threshold (MUST be positive) 	| `int` 	|
| **-->** `stake` 	| Amount of quote asset to use when buying 	| `int` 	|
| **-->** `mode` 	| How to treat dips 	| `string` 	|
| **-->** `tiers[]` 	| Tiered percentages (MUST be positive)<br>Only used if `mode` is `tiered` 	| `int[]` 	|
| **>** `discord` 	| Options for discord 	| *Array* 	|
| **-->** `enabled` 	| If discord should be enabled or not 	| `bool` 	|
| **-->** `token` 	| Bot token 	| `string` 	|
| **-->** `channel` 	| Channel ID 	| `int` 	|

#### **Caution**
`api_key` and `api_secret` are both stored as **plaintext**!  
Plese store this bot somewhere safe with proper ACLs!
