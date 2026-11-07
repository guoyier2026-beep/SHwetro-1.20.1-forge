# Shwetro Unofficial Minecraft 1.20.1 Port

## Disclaimer

This project is an unofficial community-maintained compatibility port of Shwetro for Minecraft 1.20.1.

This project is not affiliated with, endorsed by, or maintained by the original author.

The purpose of this repository is to provide compatibility support for a newer Minecraft version. It does not represent an official release, continuation, or replacement of the original project.

All copyrights, trademarks, and other rights remain with their respective owners.

---

## 本分支的改动：与 TianjinMetro 共存（`compat/tianjin-metro`）

> 本节由 `ChihayaAnonQWQ` 的 fork 添加，**只改了一个 Mixin 配置项**，不含任何其它的代码改动。

### 现象

同时安装本模组与 [TianjinMetro - MTR3 Adapted Edition](https://gitee.com/lingxii/tianjin-metro-mtr3-adapted-edition)
（`TianjinMetro-forge-1.20.1-1.0.2.jar`，modId `tjmetro`）时，游戏**在模组加载阶段直接崩溃**：

```
java.lang.Exception: Mod Loading has failed

Caused by 0: org.spongepowered.asm.mixin.transformer.throwables.MixinTransformerError:
              An unexpected critical error was encountered
Caused by 1: org.spongepowered.asm.mixin.throwables.MixinApplyError:
              Mixin [shmetro.mixins.json:MTRSignMixin from mod (unknown)]
              from phase [DEFAULT] in config [shmetro.mixins.json] FAILED during APPLY

InvalidInjectionException: @At("INVOKE") on mtr/render/RenderRailwaySign::injectRenderingShanghaiSpecificSign
  with priority 1000 cannot inject into
  mtr/render/RenderRailwaySign::drawSign(...)
  merged by ziyue.tjmetro.mixin.RenderRailwaySignMixin with priority 1000

Failure message: Yomi's Minecraft Transit Railway (mtr) encountered an error
                 during the sided_setup event phase
```

### 原因

两个模组抢的是 MTR 的同一个渲染方法 `mtr.render.RenderRailwaySign#drawSign`：

| 模组 | 手法 | 说明 |
| --- | --- | --- |
| **TianjinMetro** (`ziyue.tjmetro.mixin.RenderRailwaySignMixin`) | `@Overwrite` | 把 MTR 的 `drawSign` **整个方法体替换掉** |
| **本模组** (`com.xhg78999.shmetro.mixin.MTRSignMixin`) | `@Inject` | 往 `drawSign` 里的 `DrawTexture#drawTexture` 调用点插代码，并且带一个 `@Slice`：`from = ClientCache#requestStationIdToPlatforms`，`to = IDrawing#drawStringWithFont` |

`drawSign` 被 TianjinMetro 整体替换后，原方法里的两个 slice 锚点
（`ClientCache.requestStationIdToPlatforms` 与 `IDrawing.drawStringWithFont`）**在新方法体里都不存在**，
所以本模组的注入点永远解析不到 → `InvalidInjectionException` → MTR 在 `sided_setup` 阶段失败 → 游戏崩溃。

> 补充：Mixin 0.8.5 的 `MixinConfig` 中 `priority` / `mixinPriority` 是 `transient` 字段，
> 在 `*.mixins.json` 里写 `"priority": 2000` **不会被读取**（日志里仍然报 1000），
> 所以「调整优先级让本模组先注入」这条路走不通；即便先注入成功，
> 随后的 `@Overwrite` 也会把注入结果整体覆盖掉。

### 修复方式

在 `src/main/resources/shmetro.mixins.json` 的 `client` 列表中**移除 `MTRSignMixin`**：

```diff
   "client": [
-    "DynamicRefreshMixin",
-    "MTRSignMixin"
+    "DynamicRefreshMixin"
   ],
```

- 只影响 `MTRSignMixin` 这一个注入器；`DynamicRefreshMixin` 以及模组其余全部内容（方块、物品、网络包、
  渲染器）**保持原样**，jar 内其余 700 余个条目字节未改动。
- 目标模组（`mtr`）不是本模组的依赖项，被跳过的 Mixin 不会导致任何后续报错。

### 代价与还原

- **代价**：上海地铁专属的站牌牌面渲染（`injectRenderingShanghaiSpecificSign`）不再生效；
  与 TianjinMetro 同时安装时，站牌由 TianjinMetro 的覆盖式实现接管。
- **还原**：若不装 TianjinMetro，想要上海牌面渲染，把 `MTRSignMixin` 加回 `client` 列表重新构建即可
  （本仓库 `main` 分支即原始未修改版本）。

### 验证

在整合包（Forge 1.20.1-47.4.15 + Sinytra Connector + 189 个模组）中实测：

| 检查项 | 修复前 | 修复后 |
| --- | --- | --- |
| `MTRSignMixin ... cannot inject into` | 有（崩溃） | **0 条** |
| `Failed to complete lifecycle event SIDED_SETUP` | 有 | **0 条** |
| 启动结果 | 模组加载阶段崩溃 | **正常进入主菜单**（`Sound engine started`）|

### English summary

Installing this mod together with **TianjinMetro (modId `tjmetro`)** crashes the game during mod
loading. Both mods target `mtr.render.RenderRailwaySign#drawSign`: TianjinMetro `@Overwrite`s the
whole method, while this mod `@Inject`s at a `DrawTexture#drawTexture` call site guarded by a
`@Slice` whose anchors no longer exist in the overwritten body, so the injection can never resolve.

This branch simply drops the `MTRSignMixin` entry from the `client` list of
`shmetro.mixins.json`; nothing else is touched. Shanghai-specific sign rendering is the only
casualty, and TianjinMetro's own sign renderer takes over. Re-add the entry (see `main`) if you do
not use TianjinMetro.

---

## About This Project

This repository contains a Minecraft 1.20.1 compatibility port of the Shwetro mod.

The original project was distributed as a Minecraft mod. This repository contains modifications and adaptations made to support the target Minecraft version and modding environment.

Changes in this repository may include:

- Minecraft version compatibility updates;
- Mod loader and API compatibility adjustments;
- Build system updates;
- Code modifications required for successful compilation and operation.

This repository represents an independent porting effort and does not claim to be the original development repository.

---

## Relationship with the Original Project

The original Shwetro mod is the upstream project created by its original author.

This repository is a separate, unofficial compatibility port.

The relationship between the two projects is:

- The original project is the upstream work.
- This repository contains changes made for Minecraft 1.20.1 compatibility.
- Original copyright notices and attribution information are preserved where applicable.

This project does not include any separate content that was not part of the publicly distributed version of the original mod.

---

## License Information

License information associated with the original project is preserved.

The original distributed files contained GPLv2 license information
in their metadata, while the public project page provided MIT license information.

Based on the license information available from the original distribution,
this repository follows the GPL-2.0-only license for the ported project.

The original license notices are preserved for reference.

**GNU General Public License v2.0 (GPL-2.0-only)**

The license applies according to the terms of the GPL-2.0-only license.

For details, please see the `LICENSE` file.

Under GPL-2.0-only:

- You may use, study, modify, and redistribute this project according to the license terms.
- Modified versions must comply with GPL-2.0-only requirements.
- Copyright and license notices must be retained.
- Corresponding source code is provided with distributed versions.

---

## Source Code and Modifications

The source code provided in this repository corresponds to this compatibility port.

Modifications introduced by this project are maintained through version control history.

This repository is provided in good faith for transparency, preservation, and compatibility purposes.

For the `compat/tianjin-metro` branch the complete corresponding source is provided as
`shmetro-1.20.1-tjcompat-src.zip` (and in `main` as `shmetro-1.20.1-src.zip`).
It differs from the upstream sources only in `src/main/resources/shmetro.mixins.json`.

---

## Credits

Thanks to the original author and contributors of the Shwetro project.

Original project:
[[Original project link]](https://modrinth.com/mod/shwetro)

This project is an unofficial port and is independently maintained.

---

## Additional Content

This repository does not include, depend on, or redistribute any separate
commercial resource packs or content obtained outside the publicly
distributed version of the original mod.

Only files contained in the publicly distributed original version and
modifications made for this port are included.
