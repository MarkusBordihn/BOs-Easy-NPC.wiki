# Updating / Upgrading

This page provides guidance on updating / upgrading the Easy NPCs mod to a new version.
It's important to understand that the upgrade process may vary depending on the version you are
upgrading from and to.

Make sure that you only upgrade from one major version to the next major version (e.g., from 4.x to
5.x) when you need one of the new features or bug fixes.
Otherwise, it could introduce new issues or incompatibilities to your setup.

⚠️ **Important:** All major version updates (4.x → 5.x → 6.x) contain **breaking changes** and are
not backwards compatible. Always backup your world and NPC data before upgrading between major
versions!

## General Recommendations

To ensure a smooth upgrade process, please follow these general recommendations for any update /
upgrade:

- **Backup**: Before upgrading, make sure to back up your world and the `easy_npc` folder in
  the `config` directory.
- **Store Presets**: If you have custom presets or dialogs, make sure to re-store to be sure they
  are in the latest format.
- **Read Release Notes**: Always read the release notes for the new version to understand the
  changes and new features.
- **Check Compatibility**: Make sure the new version is compatible with your Minecraft version and
  other mods you are using.
- **Test**: After upgrading, test the mod in a safe environment to ensure everything is working as
  expected.

## Version specific notes

### Upgrading to 6.x

✨ **Major Release - Breaking Changes**

The version 6.x of Easy NPCs is a complete rewrite of the mod and separates the mod into multiple
modules.
It also extends the original vanilla entities instead of using custom entities to support more
features and customization.
For this reason former versions are not compatible with 6.x and a direct upgrade is not possible.

#### Breaking changes

- **Modularization**: The mod has been split into multiple modules (Bundle, Core, Config UI), each
  with its own functionality.
  This means that you need to install the required modules for your use-case.
  See [Installation](Installation) for details.
- **Entity Extension**: The mod now extends the original vanilla entities to support more features
  and customization instead of using completely custom entities.
- **Data Format**: The data format has been changed to support the new modular system and entity
  extension.
  This means that you need to re-create your NPCs and dialogs in the new format. **NPCs from 5.x
  will not load in 6.x**.
- **Data Optimization**: The stored and used data has been optimized and reduced.
  Most of the data are now using records and enums to reduce the size and improve performance.
  This means that some data may be lost or not transferred correctly when upgrading.
- **Model Part Scaling**: It is now possible to scale individual model parts (head, arms, legs,
  etc.) for more customization.
- **Jar-in-Jar Removed**: The old jar-in-jar bundle approach has been replaced with proper module
  dependencies for better compatibility.

#### New Features in 6.x

- **Spawner Types** (6.x): Four different spawner types (Boss, Group, Single, Default) with
  predefined configurations
- **Model Part Scaling** (6.x): Scale individual body parts independently
- **Dialog Priority System** (6.3.0): Control which dialogs are shown first with priority levels
- **Dialog Conditions** (6.3.0): Show dialogs only when conditions are met (scoreboard, execution
  limits)
- **Scoreboard Actions** (6.2.0): Increase, decrease, or set scoreboard values
- **@score() Macro** (6.2.0): Display scoreboard values in dialog text
- **ON_KILL Event** (6.5.1): Trigger actions when NPC kills an entity
- **Pose Animation Control** (6.5.0): Smart/Default/None animation modes
- **New Commands**: `scale`, `sound`, `spawner`, `reload`, `name` commands
- **Epic Fight Built-in** (6.4.x): No separate integration mod needed

#### Migration Strategy

Since NPCs from 5.x won't load in 6.x, you'll need to:

1. **Export Presets**: Before upgrading, export your NPCs as presets if possible
2. **Document Configurations**: Take screenshots or notes of important NPC configurations
3. **Clean Installation**: Remove old Easy NPC files and install the appropriate 6.x modules
4. **Recreate NPCs**: Manually recreate your NPCs using the new system
5. **Test Thoroughly**: Test all NPC functionality before deploying to production

**Recommended:** Set up a test world to familiarize yourself with the new 6.x features before
migrating your main world.

### Upgrading from 4.x to 5.x

The version 5.x of Easy NPCs introduces several new features and improvements.
It is also a major update that includes breaking changes and may require some manual steps to
upgrade.
This section outlines the changes and provides guidance on upgrading from version 4.x to 5.x.

#### Breaking changes

- **Data Cleanup**: The stored and used data has been cleaned up and reduced.
  Most of the data are now using records and enums to reduce the size and improve performance.
  This means that some data may be lost or not transferred correctly when upgrading.
- **Config File**: The config files has been removed and will be replaced with a new system in the
  future.
- **Skin System**: The skin system has been reworked to be more flexible and allow for more
  customization. Furthermore, is shows error messages directly to the user if something is wrong.
- **Action System**: The action system has been reworked to be more flexible and allow to execute
  multiple actions at once in a specific order.
- **Smart Animation**: The smart animation has been reworked to be more flexible to support more
  use-cases and 3rd party mods.
- **Custom Models**: This versions directly supports custom models and animations for NPCs, please
  check the documentation for more information and the limitations. [Custom Models](CustomModels)

### Upgrading from 3.x to 4.x

The version 4.x of Easy NPCs introduces several new features and improvements.
It is also a major update as preparation for the Fabric and NeoForge port that includes breaking
changes and may require some manual steps to upgrade.
This section outlines the changes and provides guidance on upgrading from version 3.x to 4.x.

Please note that version 4.x is not 100% compatible with version 3.x for several technical reasons.

#### Breaking changes

- **Data Cleanup**: The stored and used data has been cleaned up and reduced.
  This means that some data may be lost or not transferred correctly when upgrading.
- **Fabric Port**: For the Fabric version, the mod has been ported away from the Forge API as much
  as possible.
  This means some features may be missing or behave differently, to be in line with between the
  different Mod Loaders.
- **Preset Files**: The format of the preset files has slightly changed.
  The new format is more flexible and allows for more customization, but it is not 100% backwards
  compatible with the old versions.
- **Folder Names**: All preset, texture, and model folders have been renamed to be lowercase.

#### Recommended steps

First follow the general recommendations for upgrading.

Then follow these steps in the latest 3.x version before upgrading to 4.x:

- **Latest 3.x**: Make sure you are using the latest 3.x version of Easy NPCs before upgrading to
  4.x.
- **World**: Open the world in the latest 3.x and save it before upgrading to the 4.x version.
- **Preset Files**: Open the old preset files in the latest 3.x version and re-save them.

Follow these steps when upgrading to 4.x:

- **Stop Server and Client**: Stop the server and client before upgrading.
- **Remove Old Files**: Remove the old `easy_npc` folder in the `config` directory and
  the `easy_npc/texture_cache` in our `minecraft` directory.
- **Install New Version**: Install the new version of Easy NPCs.
- **Start Server and Client**: Start the server and client and check if everything is working as
  expected.
- **Store the debug.log, latest.log, and crash-reports**: Make sure to store the logs from the first
  start after upgrading for debugging purposes or in case of issues.

If you encounter any issues or have questions, please make sure to check the Bug Reports and Support
sections first before creating a new issue.
Make sure to provide detailed information about your setup, the issue, and steps to reproduce it.
