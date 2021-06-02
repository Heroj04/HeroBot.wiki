The Configuration file `config.json` is a standard [JSON](https://www.json.org/) formatted file.  
| Property      | Type            | Description  |
| ------------- |:---------------:|:------------:|
| `botToken`    | `String`        | The Bot Token Found on the bot tab of the Discord Application Webpage, used for logging in. |
| `statusText`  | `String`        | The text displayed under the user in the status section. |
| `ownerID`     | `Array` `String` | An Array of String containing the IDs of Owners who have full permissions always. |
| `testGuild`   | `String`        | The ID of a guild used for testing (Slash Commands take a while to propogate but commands registered to a guild are instant) |
| `debugLevel`  | `Number`        | The debug Level of the bots console, (i.e., Only Info, Warning or Error Messages) |