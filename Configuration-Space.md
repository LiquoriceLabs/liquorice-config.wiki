Overview
========

Configuration Spaces can be made up of both Read-Only and Read-Write implementations. At any time, choose the one that makes the most sense for your application.

## A Note on Writable Configuration Spaces

The Writable variant of Configuration Spaces will attempt to write back to the file they read their content from, updating not only any in-memory cache they might have, but also the on disk version of the properties. Be very careful working with these as a result. Sometimes, when working with small configuration files, it may make sense to read them from their original format and cache them into a memory-backed implementation, to provide mutability within the life of the JVM, but not outside of it.


Supported Configuration Spaces
==============================

## Memory-Based

1. [MapConfigSpace] (https://github.com/LiquoriceLabs/liquorice-config/wiki/Configuration-Space#mapconfigspace)

### MapConfigSpace

This is a simple Map-backed implementation of a Configuration Space, great for testing or caching writable properties within a JVM. Not recommended for production without the use of some other form of Configuration Space in tandem. Warnings aside, here's how to use one:

```java
final ConfigSpace configSpace = new ReadableMapConfigSpace();

String applicationUrl = configSpace.getString("application.url", "http://localhost");  // Will return "http://localhost" because no value has been for the key 'application.url'

configSpace.setString("application.url", "http://example.com")

applicationUrl = configSpace.getString("application.url", "http://localhost");  // Will return "http://example.com", now that a property with the key 'application.url' has been set
```

## File-Based

1. [GsonFileConfigSpace] (https://github.com/LiquoriceLabs/liquorice-config/wiki/Configuration-Space#gsonfileconfigspace)
2. [JacksonFileConfigSpace] (https://github.com/LiquoriceLabs/liquorice-config/wiki/Configuration-Space#jacksonfileconfigspace)
3. [PropertiesFileConfigSpace] (https://github.com/LiquoriceLabs/liquorice-config/wiki/Configuration-Space#propertiesfileconfigspace)

### A Note on JSON Processing

Yes, we JSON Configuration Spaces built on top of both GSON and Jackson. Glossing over the fact GSON and Jackson may have [performance benefits for different file sizes] (http://blog.takipi.com/the-ultimate-json-library-json-simple-vs-gson-vs-jackson-vs-json/), most of the time it doesn't make sense to have multiple libraries on your classpath for the same purpose, just because they're transitive. As such, we've provided implementations using both GSON and Jackson and recommend you depend on whichever of those libraries is already used by your project

### GsonFileConfigSpace

You have yourself a JSON file

```json
{
  "simple.wiki": true,
  "days.in.year": 365,
  "application.url": "http://example.com"
}
```

You also have (hopefully) realized that either GSON is your project's approved JSON formatter or the size of each config file is always going to be small. The GsonConfigSpace is the right tool for the job! You can create one as simple as:

```java
final ConfigSpace configSpace = new ReadableGsonFileConfigSpace.Builder()
    .withConfigFormatter(...)  // The Formatter for reading content inside the file - there is a sensible default
    .withFileChannel(...)  // The json file
    .build();
```

Depending on the data types you're working with, you may also realize that you need support for some type adapters. There are two ways you can do this, implicitly and explicitly.

```java
// Implicitly
final GsonBuilder gsonBuilder = new GsonBuilder();
gsonBuilder.registerTypeAdapter(...);
final ConfigSpace configSpace = new ReadableGsonFileConfigSpace.Builder()
    ...
    .withGsonBuilder(gsonBuilder)
    .build();

// Explicitly
final ConfigSpace configSpace = new ReadableGsonFileConfigSpace.Builder()
    ...
    .withTypeAdapter(...)
    .build();
```

Now that you have a Configuration Space ready to work with, let's try some simple read-only operations on it:

```java
// Read a String value, failing if the property doesn't exist
final String applicationUrl = configSpace.getStringRequired("application.url");

// Read a String value, defaulting to http://localhost, if unset
final String applicationUrl = configSpace.getString("application.url", "http://localhost");
```

Note: Other methods exist for reading booleans, doubles, int, longs and even complex datatypes like Lists and Maps.

What if the application needs to be able to update its configuration on the fly? Use the Writable variant instead!

```java
final ConfigSpace configSpace = new WritableGsonFileConfigSpace.Builder()
    ...
    .build();

final String applicationUrl = configSpace.getStringRequired("application.url");  // applicationUrl will have the value "http://example.com"
configSpace.setString("application.url", "http://127.0.0.1:8080");
final String newApplicationUrl = configSpace.getStringRequired("application.url");  // newApplicationUrl will have the value "http://127.0.0.1:8080"
```

### JacksonFileConfigSpace

You have yourself a JSON file

```json
{
  "simple.wiki": true,
  "days.in.year": 365,
  "application.url": "http://example.com"
}
```

You also have (hopefully) realized that either Jackson is your project's approved JSON formatter or the size of each config file is always going to be very large. The JacksonConfigSpace is the right tool for the job! You can create one as simple as:

```java
final ConfigSpace configSpace = new ReadableJacksonFileConfigSpace.Builder()
    .withConfigFormatter(...)  // The Formatter for reading content inside the file - there is a sensible default
    .withFileChannel(...)  // The json file
    .build();
```

Depending on the data types you're working with, you may also realize that you need support for some registered modules. There are two ways you can do this, implicitly and explicitly.

```java
// Implicitly
final ObjectMapper objectMapper = new ObjectMapper();
objectMapper.registerModule(...);
final ConfigSpace configSpace = new ReadableJacksonFileConfigSpace.Builder()
    ...
    .withObjectMapper(objectMapper)
    .build();

// Explicitly
final ConfigSpace configSpace = new ReadableJacksonFileConfigSpace.Builder()
    ...
    .withRegisteredModule(...)
    .build();
```

Now that you have a Configuration Space ready to work with, let's try some simple read-only operations on it:

```java
// Read a String value, failing if the property doesn't exist
final String applicationUrl = configSpace.getStringRequired("application.url");

// Read a String value, defaulting to http://localhost, if unset
final String applicationUrl = configSpace.getString("application.url", "http://localhost");
```

Note: Other methods exist for reading booleans, doubles, int, longs and even complex datatypes like Lists and Maps.

What if the application needs to be able to update its configuration on the fly? Use the Writable variant instead!

```java
final ConfigSpace configSpace = new WritableJacksonFileConfigSpace.Builder()
    ...
    .build();

final String applicationUrl = configSpace.getStringRequired("application.url");  // applicationUrl will have the value "http://example.com"
configSpace.setString("application.url", "http://127.0.0.1:8080");
final String newApplicationUrl = configSpace.getStringRequired("application.url");  // newApplicationUrl will have the value "http://127.0.0.1:8080"
```

### PropertiesFileConfigSpace

You have yourself a properties file

```
simple.wiki=true
days.in.year=365
application.url=http://example.com
```

You can create a PropertiesFileConfigSpace as simple as:

```java
final ConfigSpace configSpace = new ReadablePropertiesFileConfigSpace.Builder()
    .withConfigFormatter(...)  // The Formatter for reading content inside the file - there is a sensible default
    .withFileChannel(...)  // The json file
    .build();
```

Now that you have a Configuration Space ready to work with, let's try some simple read-only operations on it:

```java
// Read a String value, failing if the property doesn't exist
final String applicationUrl = configSpace.getStringRequired("application.url");

// Read a String value, defaulting to http://localhost, if unset
final String applicationUrl = configSpace.getString("application.url", "http://localhost");
```

Note: Other methods exist for reading booleans, doubles, int, longs and even complex datatypes like Lists and Maps.

What if the application needs to be able to update its configuration on the fly? Use the Writable variant instead!

```java
final ConfigSpace configSpace = new WritablePropertiesFileConfigSpace.Builder()
    ...
    .build();

final String applicationUrl = configSpace.getStringRequired("application.url");  // applicationUrl will have the value "http://example.com"
configSpace.setString("application.url", "http://127.0.0.1:8080");
final String newApplicationUrl = configSpace.getStringRequired("application.url");  // newApplicationUrl will have the value "http://127.0.0.1:8080"
```
