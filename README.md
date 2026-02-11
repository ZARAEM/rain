<div align="center">
	<img height="150" alt="Rain logo" src="https://codeberg.org/raincord/rain/raw/branch/main/rain-temp.png" />
</div>
 
### [![Discord](https://img.shields.io/discord/1368145952266911755?logo=discord&logoColor=%23ffffffff&color=%231D88CF&link=https%3A%2F%2Fdiscord.gg%2F6cN7wKa8gp)](https://discord.gg/6cN7wKa8gp) [![Static Badge](https://img.shields.io/badge/kofi-cocobo1-%23FF6433?style=flat&logo=ko-fi&labelColor=%23ffffff)](https://www.ko-fi.com/cocobo1) ![Codeberg Last Commit](https://img.shields.io/gitea/last-commit/raincord/rain?gitea_url=https%3A%2F%2Fwww.codeberg.org&logo=codeberg&logoColor=%23ffffffff)

# Welcome to **rain**
rain is a work-in-progress custom Discord client for android, designed to be lightweight and feature-packed!

## What is rain?
rain is a work-in-progress custom client for discord aimed at being written from the ground up, depending on code from as little projects as possible (minus the kotlin side).

## When will rain be available and what devices will it be available for?
rain currently is still nowhere near a state where it is ready for any sort of release. as for platforms it will be available for, android is the target however iOS is something that is being planned!

## How can I support the project?
rain can be supported in many ways, you can [contribute](#Contributing), make a [bug report](#Bug-reporting) or [donate](https://www.ko-fi.com/cocobo1)

## Bug-reporting
Bug reports are a crucial part of development, they make the project more stable and make developers aware of issues. before filing an issue please make sure it isnt a duplicate

## Contributing
Contributing can be many things: a bug fix, a new plugin, translation. git commits are made in the layout of: category(target): what you did e.g. "made #### be #####"

## Getting to a patched APK
`rain` currently builds a JavaScript bundle (`dist/rain.js`), not a standalone APK by itself. The APK patching step is usually done by a host/patcher project (like Kettu/Revenge-style workflows) that injects this bundle into Discord.

Typical pipeline:
1. Build `rain` to produce `dist/rain.js`.
2. Feed that bundle into your Android patcher/injector project.
3. Build/sign the patched APK from that Android project.

### CI status in this repo
This repository now has a GitHub Actions workflow that runs lint + bundle build and uploads `dist/rain.js` as an artifact (`rain-bundle`). That artifact is what you can wire into the downstream patcher step/repo.
