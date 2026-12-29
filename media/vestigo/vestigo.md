# Vestigo

[Vestigo](https://github.com/cmgfender/playtracker) is a self-hosted game tracker. This integration shows your play time this week and today, your lifetime hours, the number of games in your library and your current streak of days played.

## Files

- `integration.yaml` contains the Vestigo API request, response mapping, computed values, and overview widget.
- `vestigo.md` documents the integration for contributors and users.

## Configuration

- `URL` — required base URL of the Vestigo server, without a trailing slash (for example, `http://vestigo:7720`).
- `TOKEN` — API token, needed only when Vestigo has a password. Make one in Vestigo under **Settings → TV, calendar & API tokens**. It is sent as a Bearer token and only reads.

The integration queries `/api/v1/widget`. The overview widget refreshes every 5 minutes and links to the configured Vestigo URL.
