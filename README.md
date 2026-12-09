# Titanic

Titanic is a Paper/Bukkit plugin that tries to stop boats from sinking in sloped water, currents and waterfalls ([MC-91206][1]). This repository is a maintained fork of [Gamealition/Titanic][2], updated for modern Paper.

The plugin is not perfect. Since Minecraft 1.9, boat movement whilst riding is handled by the client. The plugin has to fight against the client's movements by setting velocity, so rides can still feel jerky, and it is too difficult to emulate pre-1.9 behavior.

Titanic used to be ToughBoats, a plugin originally written by [Cyclometh][3]. Before 1.9, ToughBoats fixed a variety of boat problems. That code lives on in the upstream `legacy` branch.

[1]: https://bugs.mojang.com/browse/MC-91206
[2]: https://github.com/Gamealition/Titanic
[3]: https://github.com/Cyclometh

# Supported versions

* **Paper 26.2, 26.3 and 26.4** (26.4 tested on alpha build 57; one jar covers all three), and newer Paper builds as long as the Boat and fluid BlockData APIs stay compatible
* Java 25 (the version Paper 26.x requires)
* All boat types present in the running Minecraft version, including oak, spruce, birch, jungle, acacia, dark oak, mangrove, cherry, pale oak, bamboo rafts, their chest variants, and poplar boats on 26.3+

The original Gamealition releases targeted Minecraft 1.9.4–1.11.

# Links

* [Downloads](https://github.com/VashaTS/Titanic/releases)
* [Original repository](https://github.com/Gamealition/Titanic)
* [Original BukkitDev page](https://dev.bukkit.org/projects/titanic-boatfix)

# Behavior

Titanic is able to push boats upwards if they:

* Spawn or otherwise end up underwater
* Attempt to enter a current or slope
* Float down a current or stream
* Enter a waterfall
* Start sinking because of partial exposure to a waterfall

Titanic has trouble with:

* Smooth rides; Titanic works by setting velocity on ridden boats. This interrupts momentum on the client side, making movement jerky or unpredictable.
* When entering a water ramp, it takes a while before a ridden boat jumps up to the surface
* Keeping players attached; if a boat has been underwater too long, the client will force a dismount. This cannot be solved by cancelling `VehicleExitEvent` as there is no reliable way to tell when a player is intentionally dismounting.
* Waterfalls/elevators; sometimes boats may shoot too far up too fast, or shoot through the water
* Sometimes, riding on a boat that runs aground from current gets stuck in a rapid up and down client-side movement

The plugin has no commands or configuration. Drop the jar into the server `plugins` folder and restart. It runs on the server only; players do not need a client mod.

# Building

You need **JDK 25** and **Maven 3.9+**.

```bash
git clone https://github.com/VashaTS/Titanic.git
cd Titanic
mvn -DskipTests package
```

The plugin jar is written to `target/Titanic-2.0.1.jar`.

# Credits and license

Titanic is released under the [MIT License](LICENSE).

* Original ToughBoats / Titanic authors: [Cyclometh](https://github.com/Cyclometh) and [Roy Curtis](https://github.com/RoyCurtis) ([Gamealition](https://github.com/Gamealition/Titanic))
* This maintained fork: [VashaTS](https://github.com/VashaTS/Titanic)

Developer notes about the original unsinking algorithm are in [DEVNOTES.md](DEVNOTES.md).
