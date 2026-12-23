# MorphLite 1.12.2 (Forge) — experimental source

A lightweight Forge 1.12.2 morph/disguise prototype. Target Forge: `1.12.2-14.23.5.2860`.

## Included
- Survival unlocks a registered living entity after the player kills it.
- Creative mode may select any registered living entity without unlocking it.
- Press `Y` to open a searchable, scrollable list. Locked forms are shown but cannot be selected in Survival.
- The server validates each morph request; `Human` clears the disguise.
- The selected mob's registered client renderer/model is used as a visual disguise for the player, and the state is synchronized to clients so other players can see it.
- Vanilla and mod-registered living entity types are discovered from Forge's entity registry.

## Build (requires internet and Java 8)
This is an old ForgeGradle 2.3 project. Use a Java 8 environment and run:

```bash
gradle setupDecompWorkspace
 gradle build
```

The output, if the legacy toolchain resolves successfully, should be in `build/libs/`.

## Important limitations
This is **not** a full ability/attribute morph. It replaces the rendered player model only. The player keeps player health, hitbox, movement, inventory, attacks, AI and interactions. It cannot generically reproduce each mob's special attacks or boss mechanics. Some modded entities require custom spawn data and may fail to instantiate as a client-side display model. It has not been compiled or tested against a live Forge 1.12.2 installation, so treat it as experimental and back up worlds before testing.


## Chạy trên Android bằng PojavLauncher
Bản ZIP này là mã nguồn, không phải mod JAR. PojavLauncher chỉ nạp mod sau khi dự án
được biên dịch thành file `.jar`. Cần build bằng môi trường ForgeGradle 2.3 + JDK 8
trên máy có kết nối tải dependency; sau đó chép JAR vào `.minecraft/mods` của profile
Forge 1.12.2. Không đổi tên ZIP thành JAR.

## Build without a PC (Android phone + GitHub Actions)
1. Create a GitHub repository and upload the contents of this project (the folder contents, not the outer ZIP).
2. Open the repository's **Actions** tab and run **Build MorphLite 1.12.2** using **Run workflow**.
3. If the workflow succeeds, open its run and download the `MorphLite-1.12.2` artifact. It contains the built JAR.
4. Put that JAR in PojavLauncher's `.minecraft/mods` folder and launch Forge 1.12.2.

The workflow is provided as a build route, not proof that compilation has succeeded. Legacy ForgeGradle dependency resolution may still fail; inspect the Actions log if it does.
