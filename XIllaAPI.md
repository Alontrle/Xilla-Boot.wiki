# XillaAPI Class

The `XillaAPI` class provides a variety of static methods for interacting with `Manager` and `SettingsFile` instances in the Xilla Boot framework.

## Method Details

- `getManager(String name)`

   This method takes the name of a `Manager` as input and returns the `Manager` instance associated with that name. If no `Manager` by that name is found, it throws a `RuntimeException`.

```java
public static <T extends Manager> T getManager(String name)
```