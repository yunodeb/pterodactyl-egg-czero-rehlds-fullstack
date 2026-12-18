# Counter-Strike Condition Zero – ReHLDS Full Stack

A complete Counter-Strike Condition Zero server installation for Pterodactyl, powered by ReHLDS and an extensive plugin stack.

Designed for easy deployment, automated installation and a modern Counter-Strike Condition Zero server environment.

## Features

- **ReHLDS** – Enhanced Half-Life Dedicated Server engine.
- **ReGameDLL_CS** – Enhanced Counter-Strike and Condition Zero game DLL.
- **MetaMod-R** – MetaMod plugin loader.
- **AMX Mod X 1.10** – Server-side scripting framework.
- **ReAPI** – Extended ReHLDS and ReGameDLL functionality.
- **Reunion** – Steam and non-Steam client support.
- **ReChecker** – Resource integrity checking.
- **WHBlocker** – Wallhack detection and prevention.
- **ReAuthCheck** – Authentication checks.
- **ReVoice** – Voice communication improvements.
- **ReSemiclip** – Semiclip functionality.
- **HitBox Fix** – Hitbox improvements.

## Automatic Installation

The Egg automatically downloads and installs the required server components.

### Automatically Detected GitHub Releases

The following components use GitHub's latest release API during installation:

- ReHLDS
- ReGameDLL_CS
- MetaMod-R
- ReAPI
- Reunion
- ReChecker
- ReVoice
- ReSemiclip

New installations automatically retrieve the latest matching GitHub release available at installation time.

### Fixed Versions

| Component | Version |
|---|---|
| AMX Mod X | 1.10.0-git5391 |
| WHBlocker | 1.5.697 |
| ReAuthCheck | 0.1.6 |
| HitBox Fix | 2.0.3 |

## Configuration

| Variable | Default |
|---|---|
| Server Hostname | CS CZ ReHLDS |
| Default Map | de_dust2_cz |
| Max Players | 32 |
| VAC Port | 26900 |

The primary server port is managed directly by Pterodactyl.

## Requirements

- Pterodactyl Panel
- Linux Docker environment
- Internet access during installation
- SteamCMD-compatible server installation

## Installation

1. Download the Egg JSON file.
2. Open your Pterodactyl Panel.
3. Navigate to Nests and select your desired Nest.
4. Import the Egg.
5. Create a new server using the imported Egg.
6. Start the server and let the automatic installation complete.

## Verification

Use the following commands in the server console:

```text
meta list
amxx list
amxx modules
version
game version
```

## Important Notes
- This Egg installs Counter-Strike Condition Zero using the czero game directory.
- ReGameDLL_CS Linux builds may use the cstrike directory internally, the installer handles this when copying files into the Condition Zero installation.
- GitHub-based components are updated according to the latest matching release available during installation.
- Automatically detected releases are not necessarily stable releases.
- Fixed-version components are not automatically updated.
- Reinstalling the server may retrieve newer component versions.
- Back up existing configurations before reinstalling.

## Credits & Acknowledgements

This Egg relies on the following open-source projects and their respective developers:

- [ReHLDS](https://github.com/rehlds/ReHLDS)
- [ReGameDLL_CS](https://github.com/rehlds/ReGameDLL_CS)
- [MetaMod-R](https://github.com/rehlds/Metamod-R)
- [AMX Mod X](https://www.amxmodx.org/)
- [ReAPI](https://github.com/rehlds/ReAPI)
- [ReUnion](https://github.com/rehlds/ReUnion)
- [ReChecker](https://github.com/rehlds/rechecker)
- [WHBlocker](https://github.com/3bdulrahmanOthman/WHBlocker-v1.5.697-backup)
- [ReAuthCheck](https://github.com/3bdulrahmanOthman/ReAuthCheck-v0.1.6-backup)
- [ReVoice](https://github.com/rehlds/ReVoice)
- [ReSemiclip](https://github.com/rehlds/resemiclip)
- [HitBox Fix](https://github.com/Garey27/hitbox_fixer)

Special thanks to all the developers and contributors who maintain these projects and make this server stack possible.

This Pterodactyl Egg is an independent integration project and is not officially affiliated with the developers of the components listed above.

## License

MIT License.
