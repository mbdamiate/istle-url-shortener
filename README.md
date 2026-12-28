# Istle URL Shortener

A small service written in [Istle](https://github.com/mbdamiate/istle) that gives short names to addresses: `http://127.0.0.1:8090/docs` leads to the page that you chose. It is also the service with which the project of Istle uses its own releases, with the [web framework](https://github.com/mbdamiate/istle-web-framework) and the [event store](https://github.com/mbdamiate/istle-event-store).

**It is for one person, on their own machine.** It has no users nor passwords: whoever reaches it can create and delete links, so it listens only on `127.0.0.1`.

## Running it

It needs Istle 0.1.0 or later, OpenSSL and `git`, as `istle doctor` tells. In a copy of this repository:

```sh
istle packages fetch --locked
istle main.ist
```

Then open <http://127.0.0.1:8090/>. The page lists the links, with their visits, and has a form to create one, with a name or with one that the service chooses.

| Variable | Meaning | Without it |
| --- | --- | --- |
| `SHORTENER_ADDRESS` | The address where it listens | `127.0.0.1` |
| `SHORTENER_PORT` | The port | `8090` |
| `SHORTENER_DATA` | The directory of its data | `data` |

- `/health` answers `{"links":0,"status":"ok"}`, with the number of links.
- Each request writes a line in the standard output, with its status and how many milliseconds it took.
- Names have lowercase letters, digits and hyphens. Capitals count as lowercase.

## Keeping it running on macOS

`launchd/local.istle.url-shortener.plist` runs it while the user is logged in, with the Istle in `~/.local/bin`. In a copy of this repository, this writes the paths of this machine in it and starts it:

```sh
sed -e "s|HOME|$HOME|" -e "s|PROJECT|$PWD|" launchd/local.istle.url-shortener.plist \
    >~/Library/LaunchAgents/local.istle.url-shortener.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/local.istle.url-shortener.plist
```

- Its data is in `~/Library/Application Support/istle-url-shortener`, and what it writes in `~/Library/Logs/istle-url-shortener.log`.
- After a change here, or a new Istle: `launchctl kickstart -k gui/$(id -u)/local.istle.url-shortener`.
- To stop it for good: `launchctl bootout gui/$(id -u)/local.istle.url-shortener`, and then delete the file in `~/Library/LaunchAgents`.

For Linux, *Istle Services* shows [a file for `systemd`](https://github.com/mbdamiate/istle/blob/main/docs/services.md).

## Its data

The directory has the `key` that signs the cookies, made at the first start, and `links/`, a store of events: each name has a history, with what was created, visited and deleted. What the service answers comes from memory, made again from the events when it starts. Copy the directory as a backup while the service is stopped.

## Tests

```sh
istle test
```

One of them starts the program, with the `istle` that the variable `ISTLE` names, or the one in the `PATH`.
