# Wing Commander Prophecy: BattleCom - project site

Website and multiplayer server list of **Wing Commander Prophecy: BattleCom** (WCP BattleCom), a fan-made add-on
package for the Wing Commander Prophecy 30th Anniversary Edition.

This repository holds only the website and the server list, not the source of the package. There is no public download
yet.

This is an unofficial fan project. It is not affiliated with or endorsed by Electronic Arts. Wing Commander is a
trademark of Electronic Arts. The repository holds no game files; a legally owned copy of the game is required.

Plain HTML and CSS, no build step, for GitHub Pages from the `main` branch root.

## The server list (`servers.json`)

The rendezvous servers that internet games of the multiplayer use. The players of a session meet on one of them and then
connect directly to each other: the game traffic does not pass the server, and the server never receives the session key.

```json
{ "version": 1,
  "rendezvous": [ { "region": "eu", "address": "HOST:PORT", "name": "Europe" } ] }
```

| member | meaning |
|---|---|
| `region` | short unique name; every player of a session must know the same names |
| `address` | IPv4 address or host name, and port |
| `name` | text for people |

A server that moves is changed here. Check that the file is still valid JSON before pushing. Servers are added by the
project owner only.
