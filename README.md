# No Runes

[![Available on Modrinth](https://img.shields.io/badge/Available%20on-Modrinth-00AF5C?style=for-the-badge&logo=modrinth&logoColor=white)](https://modrinth.com/mod/no-runes)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.21.1-62B47A?style=for-the-badge&logo=minecraft&logoColor=white)](https://www.minecraft.net/)
[![Fabric](https://img.shields.io/badge/Mod%20Loader-Fabric-DBB69B?style=for-the-badge&logo=fabricmc&logoColor=black)](https://fabricmc.net/)

Fabric mod for Minecraft 1.21.1 that disables consumable rune/stone costs for spells registered through **Spell Engine**, using a Mixin on the ammunition resolution pipeline.

---

## 1. Problem & Solution

### Problem
Spell Engine validates item-based spell costs inside:

```java
net.spell_engine.internals.cost.Ammo#ammoForSpell(
    PlayerEntity player,
    Spell spell,
    ItemStack casterStack
)
```

If `spell.cost.item` is set and the player does not hold the required item/amount, `ammoForSpell` returns `Ammo.Result(satisfied = false, ...)`, causing the cast to abort with a `Missing <Rune Name>` message.

### Solution
`No Runes` injects at `HEAD` of `Ammo#ammoForSpell` with `cancellable = true`. If the spell's cost item belongs to an enabled namespace/toggle, the method is short-circuited with:

```java
new Ammo.Result(true, null, 0, List.of())
```

This marks the cost as satisfied with `consume = 0` and no sources, so no item is checked or consumed.

---

## 2. Implementation

### Mixin target
* **Target class:** `net.spell_engine.internals.cost.Ammo`
* **Method:** `ammoForSpell(PlayerEntity, Spell, ItemStack)`
* **Injection:** `@Inject(method = "ammoForSpell", at = @At("HEAD"), cancellable = true)`
* **Result type:** `Ammo.Result(boolean satisfied, Ammo.Searched item, int consume, List<Ammo.Source> sources)`

### Resolution logic
The cost item ID is read from `spell.cost.item.id` and parsed as an `Identifier`:

| Mod / Namespace | Matched paths | Config flag |
|---|---|---|
| `wizards` | any | `perMod.wizards` |
| `paladins`, `priests` | any | `perMod.paladinsAndPriests` |
| `mrpg_lib` | `aqua_stone`, `terra_stone`, `storm_stone` | `perMod.elementalWizards` |

Unmatched namespaces or disabled flags fall through to vanilla Spell Engine behavior.

### Environment
* **Loader:** Fabric
* **Minecraft:** 1.21.1
* **Java:** 21
* **Mappings:** Yarn (`1.21.1+build.3`)
* **Build:** Fabric Loom (`splitEnvironmentSourceSets`)

---

## 3. Configuration

Configuration uses **Cloth Config / AutoConfig** with a **Mod Menu** entrypoint.

* Config class: `com.norunes.config.NoRunesConfig` (`@Config(name = "norunes")`)
* Mod Menu entrypoint: `com.norunes.client.NoRunesModMenu`
* Config file: `config/norunes.json`

### JSON structure
```json
{
  "masterSwitch": true,
  "perMod": {
    "wizards": true,
    "paladinsAndPriests": true,
    "elementalWizards": true
  }
}
```

* `masterSwitch`: global kill-switch for the Mixin bypass.
* `perMod.*`: per-namespace toggles for the three supported Spell Engine RPG mods.

---

## 4. Dependencies

### Required
* **Fabric Loader** (`>=0.16.0`)
* **Fabric API**
* **Cloth Config API** (`15.x` for 1.21.1)

### Optional
* **Mod Menu** — required only to expose the config screen in-game

### Target / Compatibility
* **Spell Engine** `1.10.9+1.21.1` (`modCompileOnly` at build time)
* **Wizards**
* **Paladins & Priests**
* **Elemental Wizards RPG** (`mrpg_lib` elemental stones)

---

## Designed for The RPG Series

The namespace and cost-item checks are written specifically for **The RPG Series** ecosystem built on **Spell Engine** (`wizards`, `paladins` / `priests`, and `elemental_wizards_rpg` via `mrpg_lib`), matching the `Spell.Cost.Item` definitions used by those mods.

---

# Project Files

## `gradle.properties`
```properties
org.gradle.jvmargs=-Xmx1G
org.gradle.parallel=true
org.gradle.configuration-cache=true

# Fabric Properties
minecraft_version=1.21.1
yarn_mappings=1.21.1+build.3
loader_version=0.20.1
loom_version=1.20-SNAPSHOT

# Mod Properties
version=1.0.0
group=com.norunes

# Dependencies
fabric_api_version=0.116.19+1.21.1
modmenu_version=11.0.3
cloth_config_version=15.0.140
```

## `build.gradle`
```groovy
plugins {
	id 'net.fabricmc.fabric-loom-remap' version "${loom_version}"
	id 'maven-publish'
}

repositories {
	maven {
		name = "Cloth Config"
		url = "https://maven.shedaniel.me/"
		content {
			includeGroup "me.shedaniel.cloth"
		}
	}
	maven {
		name = "TerraformersMC"
		url = "https://maven.terraformersmc.com/"
		content {
			includeGroup "com.terraformersmc"
		}
	}
}

loom {
	splitEnvironmentSourceSets()

	mods {
		"no-runes" {
			sourceSet sourceSets.main
			sourceSet sourceSets.client
		}
	}
}

dependencies {
	minecraft "com.mojang:minecraft:${minecraft_version}"
	mappings "net.fabricmc:yarn:${yarn_mappings}:v2"
	modImplementation "net.fabricmc:fabric-loader:${loader_version}"
	modImplementation "net.fabricmc.fabric-api:fabric-api:${fabric_api_version}"
	modImplementation "me.shedaniel.cloth:cloth-config-fabric:${cloth_config_version}"

	modImplementation "com.terraformersmc:modmenu:${modmenu_version}"
	modCompileOnly files('libs/spell_engine-fabric-1.10.9+1.21.1.jar')
}

processResources {
	def version = project.version
	inputs.property "version", version

	filesMatching("fabric.mod.json") {
		expand "version": version
	}
}

tasks.withType(JavaCompile).configureEach {
	it.options.release = 21
}

java {
	withSourcesJar()
	sourceCompatibility = JavaVersion.VERSION_21
	targetCompatibility = JavaVersion.VERSION_21
}

jar {
	def projectName = project.name
	inputs.property "projectName", projectName

	from("LICENSE") {
		rename { "${it}_$projectName"}
	}
}

publishing {
	publications {
		create("mavenJava", MavenPublication) {
			from components.java
		}
	}
	repositories {
	}
}
```

## `src/main/resources/fabric.mod.json`
```json
{
  "schemaVersion": 1,
  "id": "no-runes",
  "version": "${version}",
  "name": "No Runes",
  "description": "Bypass rune costs for Wizards, Paladins & Priests and Elemental Wizards spells.",
  "authors": [
    "Giacomo"
  ],
  "license": "MIT",
  "environment": "*",
  "entrypoints": {
    "main": [
      "com.norunes.NoRunes"
    ],
    "modmenu": [
      "com.norunes.client.NoRunesModMenu"
    ]
  },
  "mixins": [
    "no-runes.mixins.json",
    {
      "config": "no-runes.client.mixins.json",
      "environment": "client"
    }
  ],
  "depends": {
    "fabricloader": ">=0.16.0",
    "minecraft": "~1.21.1",
    "java": ">=21",
    "fabric-api": "*",
    "cloth-config": "*"
  },
  "suggests": {
    "modmenu": "*"
  }
}
```

## `src/main/resources/no-runes.mixins.json`
```json
{
  "required": true,
  "package": "com.norunes.mixin",
  "compatibilityLevel": "JAVA_21",
  "mixins": [
    "AmmoMixin"
  ],
  "injectors": {
    "defaultRequire": 1
  }
}
```

## `src/client/resources/no-runes.client.mixins.json`
```json
{
  "required": true,
  "package": "com.norunes.client.mixin",
  "compatibilityLevel": "JAVA_21",
  "client": [
    "ExampleClientMixin"
  ],
  "injectors": {
    "defaultRequire": 1
  }
}
```

## `src/main/resources/assets/no-runes/lang/en_us.json`
```json
{
  "text.autoconfig.norunes.title": "No Runes",
  "text.autoconfig.norunes.option.masterSwitch": "Master Switch",
  "text.autoconfig.norunes.option.masterSwitch.@Tooltip": "Enable or disable rune bypass globally.",
  "text.autoconfig.norunes.option.perMod": "Per Mod",
  "text.autoconfig.norunes.option.perMod.wizards": "Wizards",
  "text.autoconfig.norunes.option.perMod.wizards.@Tooltip": "Bypass rune checks for Wizards spells.",
  "text.autoconfig.norunes.option.perMod.paladinsAndPriests": "Paladins & Priests",
  "text.autoconfig.norunes.option.perMod.paladinsAndPriests.@Tooltip": "Bypass rune checks for Paladins & Priests spells.",
  "text.autoconfig.norunes.option.perMod.elementalWizards": "Elemental Wizards",
  "text.autoconfig.norunes.option.perMod.elementalWizards.@Tooltip": "Bypass rune checks for Elemental Wizards spells."
}
```

## `src/main/resources/assets/no-runes/lang/it_it.json`
```json
{
  "text.autoconfig.norunes.title": "No Runes",
  "text.autoconfig.norunes.option.masterSwitch": "Interruttore generale",
  "text.autoconfig.norunes.option.masterSwitch.@Tooltip": "Attiva o disattiva globalmente il bypass delle rune.",
  "text.autoconfig.norunes.option.perMod": "Per mod",
  "text.autoconfig.norunes.option.perMod.wizards": "Wizards",
  "text.autoconfig.norunes.option.perMod.wizards.@Tooltip": "Bypassa il controllo delle rune per le spell di Wizards.",
  "text.autoconfig.norunes.option.perMod.paladinsAndPriests": "Paladins & Priests",
  "text.autoconfig.norunes.option.perMod.paladinsAndPriests.@Tooltip": "Bypassa il controllo delle rune per le spell di Paladins & Priests.",
  "text.autoconfig.norunes.option.perMod.elementalWizards": "Elemental Wizards",
  "text.autoconfig.norunes.option.perMod.elementalWizards.@Tooltip": "Bypassa il controllo delle rune per le spell di Elemental Wizards."
}
```

## `src/main/java/com/norunes/NoRunes.java`
```java
package com.norunes;

import com.norunes.config.NoRunesConfig;
import me.shedaniel.autoconfig.AutoConfig;
import me.shedaniel.autoconfig.serializer.GsonConfigSerializer;
import net.fabricmc.api.ModInitializer;

public class NoRunes implements ModInitializer {

	public static final String MOD_ID = "no-runes";

	@Override
	public void onInitialize() {
		AutoConfig.register(NoRunesConfig.class, GsonConfigSerializer::new);
	}
}
```

## `src/main/java/com/norunes/config/NoRunesConfig.java`
```java
package com.norunes.config;

import me.shedaniel.autoconfig.ConfigData;
import me.shedaniel.autoconfig.AutoConfig;
import me.shedaniel.autoconfig.annotation.Config;
import me.shedaniel.autoconfig.annotation.ConfigEntry;

@Config(name = "norunes")
public class NoRunesConfig implements ConfigData {

    @ConfigEntry.Gui.Tooltip
    public boolean masterSwitch = true;

    @ConfigEntry.Gui.CollapsibleObject
    public PerMod perMod = new PerMod();

    public static class PerMod {
        @ConfigEntry.Gui.Tooltip
        public boolean wizards = true;

        @ConfigEntry.Gui.Tooltip
        public boolean paladinsAndPriests = true;

        @ConfigEntry.Gui.Tooltip
        public boolean elementalWizards = true;
    }

    public static NoRunesConfig get() {
        return AutoConfig.getConfigHolder(NoRunesConfig.class).getConfig();
    }
}
```

## `src/main/java/com/norunes/mixin/AmmoMixin.java`
```java
package com.norunes.mixin;

import com.norunes.config.NoRunesConfig;
import net.minecraft.entity.player.PlayerEntity;
import net.minecraft.item.ItemStack;
import net.minecraft.util.Identifier;
import net.spell_engine.api.spell.Spell;
import net.spell_engine.internals.cost.Ammo;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfoReturnable;

import java.util.List;

@Mixin(Ammo.class)
public class AmmoMixin {

    @Inject(method = "ammoForSpell", at = @At("HEAD"), cancellable = true)
    private static void noRunes$skipRuneCheck(PlayerEntity player, Spell spell, ItemStack casterStack,
                                              CallbackInfoReturnable<Ammo.Result> cir) {
        NoRunesConfig config = NoRunesConfig.get();
        if (!config.masterSwitch) return;
        if (spell == null || spell.cost == null || spell.cost.item == null) return;

        String itemId = spell.cost.item.id;
        if (itemId == null) return;

        Identifier id = Identifier.tryParse(itemId);
        if (id == null) return;

        String ns = id.getNamespace();
        String path = id.getPath();

        boolean bypass = switch (ns) {
            case "wizards" -> config.perMod.wizards;
            case "paladins", "priests" -> config.perMod.paladinsAndPriests;
            case "mrpg_lib" -> {
                boolean elementalStone =
                        path.equals("aqua_stone")
                     || path.equals("terra_stone")
                     || path.equals("storm_stone");
                yield elementalStone && config.perMod.elementalWizards;
            }
            default -> false;
        };

        if (bypass) {
            cir.setReturnValue(new Ammo.Result(true, null, 0, List.of()));
        }
    }
}
```

## `src/client/java/com/norunes/client/NoRunesModMenu.java`
```java
package com.norunes.client;

import com.norunes.config.NoRunesConfig;
import com.terraformersmc.modmenu.api.ConfigScreenFactory;
import com.terraformersmc.modmenu.api.ModMenuApi;
import me.shedaniel.autoconfig.AutoConfig;

public class NoRunesModMenu implements ModMenuApi {

    @Override
    public ConfigScreenFactory<?> getModConfigScreenFactory() {
        return parent -> AutoConfig.getConfigScreen(NoRunesConfig.class, parent);
    }
}
```

## `src/client/java/com/norunes/client/mixin/ExampleClientMixin.java`
```java
package com.norunes.client.mixin;

import net.minecraft.client.MinecraftClient;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfo;

@Mixin(MinecraftClient.class)
public class ExampleClientMixin {

    @Inject(at = @At("HEAD"), method = "run")
    private void run(CallbackInfo info) {
    }
}
```
