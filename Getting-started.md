## Administrators

Simply install the Unite jar file in the /plugins folder of your _Minecraft: Java Edition_ server running Bukkit/Spigot/Paper. [Download](https://www.spigotmc.org/resources/unite.95217/)

## Developers

To use this API, either add the Unite jar to your Java build path or as a Maven dependency via Jitpack:

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```
```xml
<dependency>
    <groupId>com.github.PikaMug</groupId>
    <artifactId>Unite</artifactId>
    <version>-SNAPSHOT</version>
</dependency>
```

Then, add Unite as a dependency (or soft-dependency, if you can live without it) to your plugin.yml file:

```yaml
depend: [Unite]
```

Next, get the current party service provider and do your thing:

```java
final PartyProvider partyProvider;

@Override
public void onEnable() {
    if (getServer().getPluginManager().getPlugin("Unite") != null) {
        final RegisteredServiceProvider<PartyProvider> rsp = getServer().getServicesManager().getRegistration(PartyProvider.class);
        if (rsp != null) {
            partyProvider = rsp.getProvider();
        }
    }
    
    if (partyProvider != null) {
        final String partyId = partyProvider.getPartyId(Bukkit.getPlayer("Jeb").getUniqueId());
        for (final UUID memberId : partyProvider.getMembers(partyId)) {
            Bukkit.getPlayer(memberId).sendMessage("Welcome to Jeb's party!");
        }
    }
}
```

Lastly, don't forget to register any listeners if you plan on tracking [party events](https://github.com/PikaMug/Unite/tree/main/src/main/java/me/pikamug/unite/api/events).