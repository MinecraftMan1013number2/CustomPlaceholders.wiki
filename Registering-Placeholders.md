To register a placeholder, use one of the static `register` methods from the `ConfligPlaceholders` class. This method is overlooaded, so it is the same for all 3 types.
For the two dynamic types, the third parameter is for an optional unformatted double - this is intended for something like if your placeholder is a timer that is managed in seconds so that you can get both the total seconds (raw) and formatted (normal) version of the placeholder. [[example](https://github.com/MinecraftMan1013number2/CustomPlaceholders/wiki/Examples#example-21)]
```java
// Static Placeholders
ConfigPlaceholders.register(@NotNull String placeholder, @NotNull Object constantVal)

// Dynamic global values
ConfigPlaceholders.register(@NotNull String placeholder, @NotNull Supplier<T> supplier, DoubleSupplier raw) {
ConfigPlaceholders.register(@NotNull String placeholder, @NotNull Supplier<T> supplier)

// Dynamic per-player values
ConfigPlaceholders.register(@NotNull String placeholder, @NotNull Function<Player, ?> function, DoubleSupplier raw)
ConfigPlaceholders.register(@NotNull String placeholder, @NotNull Function<Player, ?> function)
```