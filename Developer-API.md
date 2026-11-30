# Developer API v1

Frontier Unbound 0.1.0-alpha.50 exposes `io.github.gwsheridan.frontierunbound.api.FrontierApi` on Fabric, Forge, and NeoForge for Minecraft Java Edition 26.3 and Java 25. Compile against the Frontier JAR for your loader and declare the mod ID `frontierunbound` as a dependency in your mod metadata. Install Frontier Unbound alongside your add-on. [API declarations](https://github.com/GWSheridan/Frontier-Unbound/blob/v0.1.0-alpha.50/common/src/minecraft/java/io/github/gwsheridan/frontierunbound/api/FrontierApi.java)

Call the registration methods during common mod initialization, before the process starts its first Minecraft world. Use identifiers under your mod's namespace. Each registration kind has its own IDs, and duplicate IDs within that kind raise an error. The API version is available as `FrontierApi.API_VERSION`.

## Register equipment, abilities, upgrades, and surfaces

```java
import io.github.gwsheridan.frontierunbound.api.FrontierApi;
import java.util.List;
import net.minecraft.resources.Identifier;
import net.minecraft.world.effect.MobEffectInstance;
import net.minecraft.world.effect.MobEffects;
import net.minecraft.world.entity.EquipmentSlot;

public final class TrailAddon {
    private static Identifier id(String path) {
        return Identifier.fromNamespaceAndPath("trailaddon", path);
    }

    public static void register() {
        FrontierApi.registerAbility(id("trail_stride"), FrontierApi.Trigger.PASSIVE,
            ctx -> ctx.player().addEffect(new MobEffectInstance(MobEffects.SPEED, 30, 0, true, false)));

        // Register trail_boots as a normal Minecraft item through your loader.
        FrontierApi.registerEquipment(id("trail_boots_binding"), id("trail_boots"),
            EquipmentSlot.FEET, id("trail_stride"));

        FrontierApi.registerAbility(id("field_recovery"), FrontierApi.Trigger.ACTIVE,
            ctx -> ctx.player().heal(2.0F));

        FrontierApi.registerUpgrade(id("field_recovery_upgrade"), "Field Recovery",
            FrontierApi.Branch.PROTECTION, FrontierApi.Tier.BASIC, 45,
            List.of(), id("field_recovery"));

        FrontierApi.registerSurfaceBehavior(id("waystation_stone"), Identifier.withDefaultNamespace("smooth_stone"),
            ctx -> ctx.player().addEffect(new MobEffectInstance(MobEffects.HASTE, 30, 0, true, false)));
    }
}
```

### Equipment and ability activation

Register the item through Minecraft or your loader. `registerEquipment` binds its item ID and one vanilla equipment slot, such as `MAINHAND`, `OFFHAND`, or `FEET`, to a registered ability. The server considers only the specified slot. The callback receives the player and the ID of the equipment binding or upgrade supplying the ability.

A `PASSIVE` ability runs at most once per player per second. An `ACTIVE` ability runs when your server-side item-use handler, command, or other interaction calls `FrontierApi.tryActivateAbility(serverPlayer, id)`. That call returns `true` when the callback completes. Add any cooldown, cost, or input handling in your mod. A player must be alive in Survival or Adventure inside an active world's unlocked territory, with matching equipment or a purchased upgrade. If both supply the same ability, the equipment source takes precedence. Ties within a source type use identifier order.

### Nexus upgrades

`registerUpgrade` takes a namespaced ID, display name, branch, minimum Nexus tier, positive FXP price, prerequisite IDs, and an ability ID. Use bare IDs such as `prospectors_ledger` for bundled upgrades and full namespaced IDs for add-on upgrades. Up to eight prerequisites and 128 total upgrades per world are supported. Frontier resolves dependencies when loading or activating a world. Check the server log for registrations skipped because of missing abilities, unresolved prerequisites, or a full catalogue.

The Nexus tree uses its existing purchase permissions, prerequisites, tier checks, price confirmation, and shared FXP balance. A command-based integration uses a quoted namespaced ID, for example `/frontier upgrade "trailaddon:field_recovery_upgrade" 45`. Frontier saves the definition and ownership in the world. Add-ons can contribute new IDs to existing worlds. Use a new ID if you want a replacement definition with different pricing or prerequisites. If a provider is removed, its saved purchase remains and its effect is unavailable until the provider returns. [Nexus and World Upgrades](Frontier-Nexus)

### Surface behaviour

`registerSurfaceBehavior` matches the exact block ID beneath a grounded player. Its callback gets the player, position, and block state once a second while Frontier progression is active and the player and supporting block are inside the permitted territory. Use the state for any per-property conditions. Vanilla item and block registration remain with your mod loader.

### Callback lifecycle

Callbacks run on the Minecraft server thread. Frontier samples passive abilities and surfaces every 20 server ticks. Keep callbacks short and use server APIs for world changes. Treat callback arguments as live game objects for the current call. A callback that throws a runtime exception is logged and disabled for that world session. Retry requires reopening the world after fixing the provider.

These registration and activation methods are the Java integration points for a future KubeJS adapter. Alpha.50 ships the Java API. A future adapter can map startup scripts to registrations and server events to `tryActivateAbility`.

The alpha.68 source build also lets pack authors assign mining FXP to registered block IDs through a datapack. [Block reward datapacks](Block-reward-datapacks)

The alpha.70 source build lets datapacks add Nexus upgrades that use Frontier's built-in effects. Java ability registrations retain their own upgrade IDs. [Nexus upgrade datapacks](Nexus-upgrade-datapacks)
