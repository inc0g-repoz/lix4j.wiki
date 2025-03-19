Instead of declaring all utility functions and variables in the same file, include them into a main file one by one and only load the main file then.

### util.script
```js
// Reflection
EMPTY_ARRAY_CLASSES = new_array("java.lang.Class", 0);
EMPTY_ARRAY_OBJECTS = new_array("java.lang.Object", 0);

// Bukkit
CLASS_BUKKIT = class_for_name("org.bukkit.Bukkit");
SERVER = CLASS_BUKKIT.getMethod("getServer", EMPTY_ARRAY_CLASSES)
        .invoke(null, EMPTY_ARRAY_OBJECTS);
PLUGIN_MANAGER = CLASS_BUKKIT.getMethod("getPluginManager", EMPTY_ARRAY_CLASSES)
        .invoke(null, EMPTY_ARRAY_OBJECTS);

// Thread local random
RANDOM = class_for_name("java.util.concurrent.ThreadLocalRandom")
        .getMethod("current", EMPTY_ARRAY_CLASSES).invoke(null, EMPTY_ARRAY_OBJECTS);

// Core plugin
PLUGIN = PLUGIN_MANAGER.getPlugin("imm2");

function broadcast(message) {
    SERVER.broadcastMessage(message);
}
```

### handlers.script
```js
MAP = new_instance("java.util.HashMap", new_array("java.lang.Object", 0));

function onBlockBreak(event) {
    player = event.getPlayer();
    name = player.getName();

    if ((value = MAP.get(name)) == null) {
        MAP.put(name, value = 1);
    } else {
        MAP.put(name, ++value);
    }

    message = "You broke " + value + " blocks.";
    player.sendMessage(message);
}

function onPlayerJoin(event) {
    player = event.getPlayer();
    bystander = PLUGIN.getBystanderAPI().wrap(player);
    vehicles = bystander.getData().getVehicles().size();
    player.sendMessage("§dWelcome, " + player.getName() + "! You own " + vehicles + " vehicles.");
	broadcast("§dWelcome " + player.getName() + " to the server!");
}

// Handles players leaving
function onPlayerQuit(event) {
    MAP.remove(event.getPlayer().getName());
}

function onPlayerInteract(event) {
    item = event.getItem();

    if (item == null) {
        return;
    }

    meta = item.getItemMeta();

    if (meta == null) {
        return;
    }

    if (!("Tester").equals(meta.getDisplayName())) {
        return;
    }

    broadcast("Test");
    item.setAmount(0);
}
```

### main.script
```js
include "util.script";
include "handlers.script";

```