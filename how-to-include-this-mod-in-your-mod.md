To make your mod include this mod, follow these steps:

1. Edit `fabric.mod.json` (your_mod/src/main/resources, probably) and add `"server-guis": "~0.0.4a"` (or whatever version you want to target) to the `"depends"` field'
```json
"depends": {
  [...]
  "server-guis": "~0.0.4a"
},
```
2. Edit `build.gradle` and add `maven { url = "https://mods.kyfexuwu.com/" }` to the `repositories` block.
```gradle
repositories{
  [...]
  maven { url = "https://mods.kyfexuwu.com/" }
}
```
3. Still in `build.gradle`, add `modImplementation("com.kyfexuwu:server-guis:0.0.4a")` to the `dependencies` block.
```gradle
dependencies {
  [...]
  modImplementation("com.kyfexuwu:server-guis:0.0.4a")
}
```
4. Finally, reload Gradle to apply your changes and to use Server GUIs in your project.

If you have any questions, please [open a new discussion](https://github.com/kyfex-uwu/server-guis/discussions/new?category=q-a) to ask.