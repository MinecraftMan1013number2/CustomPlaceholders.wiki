# Get a placeholder instance
```java
CustomPlaceholder placeholderInstance = CustomPlaceholder.getCustomPlaceholderInstance(String placeholder)
```

# Applying Placeholders
To get the value of a single placeholder, you can do either of the below
```java
ConfigPlaceholders.get(String placeholder, @Nullable Player input)
placeholderInstance.get(@Nullable Player player)
```

To fill in the placeholders within any string, you can do
```
ConfigPlaceholders.replace(String input, Player player)
```

# Getting raw value
This will return the value supplied by the DoubleSupplier if it was set in the code. If no supplier was given, the double version of the normal placeholder will be attempted at being returned. If the normal result for the placeholder is not parsable as a double, an IllegalArgumentException is thrown.
```java
CustomPlaceholder.getRawValue(@NotNull CustomPlaceholder customPlaceholder, @Nullable Player player)
placeholderInstance.getRaw(@Nullable Player player)
```