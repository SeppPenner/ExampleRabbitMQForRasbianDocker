# Project rules for Claude

## What this is

ExampleRabbitMQForRasbianDocker shows how to build and configure RabbitMQ on Docker for an ARM board
like the Raspberry Pi. There is no application code, it is a Docker image definition plus helper
scripts. `README.md` is the user documentation.

- `rabbitmq/Dockerfile`: builds from `arm32v7/rabbitmq:3.7`, enables the management, MQTT and web MQTT
  plugins and adds the config.
- `rabbitmq/rabbitmq.config` and `rabbitmq/definitions.json`: the broker configuration.
- `rabbitmq/build.sh` and `rabbitmq/start.sh`: build the image and run the container with the right
  port mapping.
- `rabbitmq/Readme.md`: a copy of the root readme next to the Docker files.

## Building and running

```bash
cd rabbitmq
./build.sh
./start.sh
```

The image is ARM specific (`arm32v7`), it is meant for a Raspberry Pi, not for an amd64 host.

## Known quirks

- **The base image is `arm32v7/rabbitmq:3.7`**, pinned and old. It is an example for that board and
  era, do not bump it as a side effect of another change.
- **`README.md` and `rabbitmq/Readme.md` are duplicates.** Change both together.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.2.0 (2026-12-18)** : Short description.`
3. Commit that, tag it with the plain version number (no `v` prefix), push the commits and the tag.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release tags sit on exact commits, so rewriting history moves the ground under a tag. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project or configuration files are **English**, regardless of the
  language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
