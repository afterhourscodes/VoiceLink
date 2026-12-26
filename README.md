# VoiceLink

**Connect Minecraft Simple Voice Chat groups with Discord voice channels.**

VoiceLink is an open-source project exploring a two-way voice bridge between Minecraft servers running [Simple Voice Chat](https://modrepo.de/minecraft/voicechat/wiki/introduction) and Discord. The goal is to let players in Minecraft and people in Discord talk together naturally, without either side having to leave their preferred platform.

> **Status: Early planning / prototype stage.** The project is being designed. Features below describe the intended direction and are not implemented yet.

## The idea

A Minecraft voice group could be linked to a Discord voice channel:

- Minecraft players speak through Simple Voice Chat as usual.
- Discord members speak through their normal Discord voice channel.
- VoiceLink routes audio between the linked spaces in both directions.
- Separate groups and channels remain separate conversations.

The aim is to build on Simple Voice Chat rather than replace it.

## Planned components

| Component | Responsibility |
| --- | --- |
| **Minecraft integration** | Connect to Simple Voice Chat and expose group audio to the bridge. |
| **Discord bot** | Join configured voice channels and handle Discord-side audio. |
| **Voice bridge** | Route audio between linked Minecraft groups and Discord channels. |
| **Group manager** | Keep links, membership, and routing organized. |

The implementation will be guided by the supported Simple Voice Chat API. A server-side audio integration is preferred over relying on a permanently connected fake Minecraft player, if the API supports the required two-way routing.

## Planned features

- [ ] Link a Simple Voice Chat group to a Discord voice channel.
- [ ] Minecraft-to-Discord voice.
- [ ] Discord-to-Minecraft voice.
- [ ] Multiple independent group/channel links.
- [ ] Create, inspect, and remove links with Discord commands.
- [ ] Clear setup instructions for server owners.
- [ ] Self-hosted deployment.

## Design goals

- **Compatibility first:** use the existing Simple Voice Chat ecosystem.
- **Self-hostable:** server owners should be able to run the bridge themselves.
- **Privacy-conscious:** audio should be relayed only as needed, not recorded or stored by default.
- **Reliable separation:** audio from one linked group must not leak into another.
- **Straightforward setup:** make configuration manageable for small communities.

## Project status

This repository is the starting point for the project. The first technical milestone is to validate the Simple Voice Chat API's group and audio interfaces, then establish the bridge protocol before implementing end-to-end audio.

## Contributing

The project is in its early planning stage, so architecture and implementation details may change. Issues and thoughtful design feedback are welcome.

## License

No license has been selected yet. Until one is added, all rights are reserved by the copyright holder.
