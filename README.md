# ChickenKiller

Counter-Strike 2 plugin for [CounterStrikeSharp](https://github.com/roflmuffin/CounterStrikeSharp) that tracks chicken kills and sends events to a configurable URL.

## Features

- Tracks when a player kills a chicken
- Sends HTTP POST request with JSON data to a specified URL
- Configurable URL via server console
- Ability to enable/disable tracking
- Custom HTTP header support for authentication

## Requirements

- Counter-Strike 2 dedicated server
- [CounterStrikeSharp](https://github.com/roflmuffin/CounterStrikeSharp) v200+
- .NET 8.0 Runtime

## Installation

1. Download the latest release from [Releases](../../releases)
2. Extract the downloaded archive
3. Copy the entire `ChickenKiller/` folder to:
   ```
   csgo/addons/counterstrikesharp/plugins/
   ```
4. Restart the server or use `css_plugins reload`

### Directory Structure After Installation

```
csgo/
└── addons/
    └── counterstrikesharp/
        └── plugins/
            └── ChickenKiller/
                └── ChickenKiller.dll
```

## Configuration

### Commands (Server Console Only)

| Command                           | Description                                                |
| --------------------------------- | ---------------------------------------------------------- |
| `gg_chicken_url <url>`            | Sets the webhook URL and **automatically enables** sending |
| `gg_chicken_off`                  | Disables event sending                                     |
| `gg_chicken_header_key <key>`     | Sets the HTTP header name for authentication               |
| `gg_chicken_header_value <value>` | Sets the HTTP header value for authentication              |

### Automatic Configuration

Add to your `server.cfg`:

```cfg
// ChickenKiller Configuration
gg_chicken_header_key "X-API-Key"
gg_chicken_header_value "your-secret-token"
gg_chicken_url "https://your-server.com/api/chicken-events"
```

## Usage

1. Start your CS2 server with CounterStrikeSharp installed
2. In the server console, enter:
   ```
   gg_chicken_url "https://your-server.com/api/chicken-events"
   ```
3. The plugin will start tracking chicken kills and sending events

To disable:

```
gg_chicken_off
```

## JSON Event Format

When a chicken is killed, the plugin sends an HTTP POST request:

```json
{
  "event": "chicken_kill",
  "steamid": "76561198279375306"
}
```

| Field     | Type   | Description                                   |
| --------- | ------ | --------------------------------------------- |
| `event`   | string | Always `"chicken_kill"`                       |
| `steamid` | string | Steam ID of the player who killed the chicken |

## Logs

The plugin logs to the server console:

- Successful event sending
- Errors during sending
- Configuration changes

## License

MIT License

## Author

CrACK

---

**Version:** 1.0.0
