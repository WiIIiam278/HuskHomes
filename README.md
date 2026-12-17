<!--suppress ALL -->
<p align="center">
    <img src="images/banner.png" alt="HuskHomes" />
    <a href="https://github.com/WiIIiam278/HuskHomes/actions/workflows/ci.yml">
        <img src="https://img.shields.io/github/actions/workflow/status/WiIIiam278/HuskHomes/ci.yml?branch=master&logo=github"/>
    </a> 
    <a href="https://repo.william278.net/#/releases/net/william278/huskhomes/">
        <img src="https://repo.william278.net/api/badge/latest/releases/net/william278/huskhomes/huskhomes-common?color=00fb9a&name=Maven&prefix=v" />
    </a> 
    <a href="https://discord.gg/tVYhJfyDWG">
        <img src="https://img.shields.io/discord/818135932103557162.svg?label=&logo=discord&logoColor=fff&color=7389D8&labelColor=6A7EC2" />
    </a> 
    <br/>
    <b>
        <a href="https://modrinth.com/plugin/huskhomes">Modrinth</a>
    </b> —
    <b>
        <a href="https://william278.net/docs/huskhomes/setup">Setup</a>
    </b> — 
    <b>
        <a href="https://william278.net/docs/huskhomes/">Docs</a>
    </b> — 
    <b>
        <a href="https://github.com/WiIIiam278/HuskHomes/issues">Issues</a>
    </b>
</p>
<br/>

**HuskHomes** is a powerful, intuitive and flexible teleportation plugin for _Minecraft: Java Edition_ servers. HuskHomes contains a meaty&mdash;but not bloated&mdash;set of player teleportation features, including set homes, warps, public homes, teleport requests, previous and offline position teleporting&mdash;and more. 

HuskHomes can be used on your Spigot or Fabric server, and with a MySQL Database even works cross-server, letting players teleport across your proxy (Bungee or Velocity) network!  

## Features
**⭐ Works cross-server** &mdash; Let players seamlessly teleport and set homes across your proxies network of servers using MySQL/MariaDB.

**⭐ Zero learning curve** &mdash; Your players already know how to use it! /sethome, /home, /tpa, /rtp—among others—are all built-in and easy-to-use.

**⭐ Quick and beautiful menus** &mdash; Sometimes, simple is better. No monolithic chest GUIs—instead, robust and beautiful interactive chat menus.

**⭐ Great admin features** &mdash; Comes with all the classic admin commands—/tp and /warp—as well as robust tools for managing other players' homes.

**⭐ Plan & Web map plugin hooks** &mdash; Stay in touch with your community through home analytics via Plan and display homes on Dynmap or BlueMap.

**⭐ Extensible API & open-source** &mdash; Still not enough? Extend the plugin with the HuskHomes API. Or, submit a pull request—we're open-source!

## Development
To build HuskHomes, simply run the following in the root of the repository (building requires Java 21):

```bash
./gradlew clean build
```

### Fabric versions
Fabric versions are managed with [Stonecutter](https://stonecutter.kikugie.dev/). To work on a version other than 26.4.1:

```bash
./gradlew :fabric:"Set active project to 1.21.1"
./gradlew :fabric:"Reset active project" # back to 26.4.1 before committing
```

## License
HuskHomes is licensed under the Apache 2.0 license.

- [License](https://github.com/WiIIiam278/HuskHomes/blob/master/LICENSE)

## Translations
Translations of the plugin locales are welcome to help make the plugin more accessible. Please submit a pull request with your translations as a `.yml` file.

- [Locales Directory](https://github.com/WiIIiam278/HuskHomes/tree/master/common/src/main/resources/locales)
- [English Locales](https://github.com/WiIIiam278/HuskHomes/tree/master/common/src/main/resources/locales/en-gb.yml)

## Links
- [Docs](https://william278.net/docs/huskhomes/) &mdash; Read the plugin documentation!
- [Modrinth](https://modrinth.com/plugin/huskhomes) &mdash; View the plugin Modrinth page (Also: [Spigot](https://www.spigotmc.org/resources/huskhomes.83767/), [Polymart](https://polymart.org/resource/huskhomes.284/), [Hangar](https://hangar.papermc.io/William278/HuskHomes), & [CurseForge](https://www.curseforge.com/minecraft/mc-mods/huskhomes/))
- [Issues](https://github.com/WiIIiam278/HuskHomes/issues) &mdash; File a bug report or feature request
- [Discord](https://discord.gg/tVYhJfyDWG) &mdash; Get help, ask questions
- [bStats](https://bstats.org/plugin/bukkit/HuskHomes/8430) &mdash; View plugin metrics

---
&copy; [William278](https://william278.net/), 2025. Licensed under the Apache-2.0 License.
