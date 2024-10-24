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

# Get the value from a placeholder instance
```java
CustomPlaceholder placeholderInstance = CustomPlaceholder.getCustomPlaceholderInstance("TIME_LEFT");
double secondsLeft = placeholderInstance.getRaw(); // 180
double formattedTimer = placeholderInstance.get(); // 03:00
```