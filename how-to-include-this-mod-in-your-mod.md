To make your mod include this mod, follow these steps:

1. Edit `gradle.properties` and add these values (replace `[version]` and `[minecraft_version]` with your values)
```properties
# Server GUIs
  server_guis_version = [version]
  server_guis_minecraft_version = [minecraft_version]
```
2. Edit `fabric.mod.json` and add to the `"depends"` field' (replace `[version]` with your version, the most updated version is `0.0.6`)
```json
"depends": {
  [...]
  "server-guis": "~[version]"
},
```
<details>
  <summary>Possible values for [version] and [minecraft_version]</summary><br>

  | Mod Versions |
  | - |
  | 0.0.6 |

  | Minecraft Versions |
  | - |
  | 1.20.1 |
  | 1.19.4 |
</details>
<br>

3. Edit `build.gradle` and add to the `repositories` block.
```gradle
repositories{
  [...]
  maven { url = "https://mods.kyfexuwu.com/" }
}
```
4. Still in `build.gradle`, add  to the `dependencies` block. (copy this as-is, no need to replace anything here)
```gradle
dependencies {
  [...]
  modImplementation("com.kyfexuwu.server-guis:server-guis-${server_guis_minecraft_version}:${server_guis_version}")
}
```
5. Finally, reload Gradle to apply your changes and to use Server GUIs in your project.

If you ever want to change the mod version, change `server_guis_version` in `gradle.properties`, and then reload Gradle.

If you have any questions, please [open a new discussion](https://github.com/kyfex-uwu/server-guis/discussions/new?category=q-a) to ask.