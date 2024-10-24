# Static
### Example 1.1
```java
// Get the max number of players allowed for something
ConfigPlaceholders.register("MAX_PLAYERS", plugin.getConfig().getInt("max-players", -1));
```

# Dynamic global
### Example 2.1
```java
// Get the time left (either formatted [first lambda] or in seconds [second lambda])
ConfigPlaceholders.register("TIME_LEFT", () -> String.format("%02d:%02d", timeLeft / 60, timeLeft % 60), () -> timeLeft);

// Used at another point in the code
CustomPlaceholder placeholderInstance = CustomPlaceholder.getCustomPlaceholderInstance("TIME_LEFT");
double secondsLeft = placeholderInstance.getRaw(); // 180
double formattedTimer = placeholderInstance.get(); // 03:00
```

### Example 2.2
```java
// Get amount of players alive in game
ConfigPlaceholders.register("PLAYERS_ALIVE", () -> gameHandler.getPlayersAlive().size());
```

# Dynamic Per-Player
```java
// Get kills of a player
ConfigPlaceholders.register("PLAYER_KILLS", (player) -> player.getStatistic(Statistic.PLAYER_KILLS));
```