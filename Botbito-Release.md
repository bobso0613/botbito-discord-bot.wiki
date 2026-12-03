# Botbito Release

**Release:** [`botbito`](https://github.com/bobso0613/botbito-discord-bot/releases/tag/botbito)  
**Published:** December 3, 2026

This release brings together Botbito’s signup and scheduling features, payout and Google Sheets workflows, guild-aware commands, and reliability improvements.

## Signup and scheduling

- Added signup functionality, including roster and schedule details.
- Added `/guildsetting` commands and made the guild settings structure more flexible.
- Updated command behavior and improved name resolution for `/mysched` and `/mycooldown`, including Discord names and nicknames.

## Payouts and Google Sheets

- Added organizer-only `/export`, payout vending status, and legacy thread migration support.
- Added payout thread editing and Google Sheets export synchronization.
- Added verified `/set share status` finalization.
- Added per-guild notification preferences and preserved the organizers associated with each export.
- Added `/resyncexport` to resynchronize exports.

## Guild statistics and notifications

- Added guild-aware `/stats` and rankings.
- Added settings for members to manage notifications by server.
- Updated `/ping` to mention only the party number.

## Reliability and maintenance

- Improved handling of WebSocket timeouts and recoverable Discord errors.
- Updated workflows, including production release automation.
- Fixed Sonar workflow issues, including behavior when `SONAR_TOKEN` is unset.
- Removed one-time migration scripts after their use.

## Documentation

The repository’s guides cover [setup and deployment](https://github.com/bobso0613/botbito-discord-bot/blob/main/guides/setup.md), [commands](https://github.com/bobso0613/botbito-discord-bot/blob/main/guides/commands.md), [payouts and Sheets](https://github.com/bobso0613/botbito-discord-bot/blob/main/guides/payouts.md), [guild schedules](https://github.com/bobso0613/botbito-discord-bot/blob/main/guides/schedules.md), and [signup Sheets](https://github.com/bobso0613/botbito-discord-bot/blob/main/guides/signup-sheets.md).

See the [full release notes](https://github.com/bobso0613/botbito-discord-bot/releases/tag/botbito) for the complete change list.