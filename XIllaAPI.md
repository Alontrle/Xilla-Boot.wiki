XillaAPI Class
--------------

The `XillaAPI` class provides a variety of static methods for interacting with `Manager` and `SettingsFile` instances in the Xilla Boot framework.

### getManager(String name)

This method takes the name of a `Manager` as input and returns the `Manager` instance associated with that name. If no `Manager` by that name is found, it throws a `RuntimeException`.

```java
public static <T extends Manager> T getManager(String name)
```

### getManager(Class clazz)

This method takes a `Class` as input and returns the `Manager` associated with that class. If no `Manager` for the class is found, it throws a `RuntimeException`.

```java
public static <T extends Manager> T getManager(Class clazz)
```

### getObject(Class<T> clazz, String key)

This method retrieves an object of a specified class with a given key from the associated `Manager`. If the `Manager` is not found or if the object does not exist, it throws a `RuntimeException`.

```java
public static <T> T getObject(Class<T> clazz, String key)
```

### getObject(String managerName, String key)

This method retrieves an object with a given key from a specified `Manager`. If the `Manager` is not found or if the object does not exist, it throws a `RuntimeException`.

```java
public static <T> T getObject(String managerName, String key)
```

### setObject(Class<T> clazz, T obj)

This method sets an object of a specified class in the associated `Manager`. If the `Manager` does not exist, it throws a `RuntimeException`.

```java
public static <T> T setObject(Class<T> clazz, T obj)
```

### setObject(String managerName, T obj)

This method sets an object in a specified `Manager`. If the `Manager` does not exist, it throws a `RuntimeException`.

```java
public static <T> T setObject(String managerName, T obj)
```

### getSetting(String settingsName, String key)

This method retrieves a setting with a given key from a specified `SettingsFile`. If the `SettingsFile` does not exist, it throws a `RuntimeException`.

```java
public static <T> T getSetting(String settingsName, String key)
```

### setSetting(String settingsName, String key, T value)

This method sets a setting with a given key and value in a specified `SettingsFile`. If the `SettingsFile` does not exist, it throws a `RuntimeException`.

```java
public static <T> void setSetting(String settingsName, String key, T value)
```

### setSettingDefault(String settingsName, String key, T value)

This method sets a default setting with a given key and value in a specified `SettingsFile`. If the `SettingsFile` does not exist, it throws a `RuntimeException`.

```java
public static <T> void setSettingDefault(String settingsName, String key, T value)
```

### getSettingsFile(String settingsName)

This method retrieves a `SettingsFile` with a given name. If the `SettingsFile` does not exist, it throws a `RuntimeException`.

```java
public static SettingsFile getSettingsFile(String settingsName)
```

### generateSettings(String fileName)

This method generates a new `SettingsFile` with a given file name and registers it with the `XillaApplication`.

```java
public static void generateSettings(String fileName)
```

### throwNullManagerError(String name)

This is a private method that throws a `RuntimeException` when a `Manager` does not exist or isnot registered. It is used internally by other methods in the `XillaAPI` class.

```java
private static void throwNullManagerError(String name)
```