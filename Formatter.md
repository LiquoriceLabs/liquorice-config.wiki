Overview
========

While [Configuration Spaces] (https://github.com/LiquoriceLabs/liquorice-config/wiki/Configuration-Space) give you insight into _how_ your configuration properties are stored, Formatters provide insight into how to read those properties back. Sometimes it's obvious, sometimes less so. For every Configuration Space, there's a standard Formatter to use, but many can be mixed and matched. What happens if you store your configuration parameters in a properties file, but each value is JSON and you want your configuration management system to handle that for you? Easy. We'll show you how.

Formatters
==========

1. [GsonConfigFormatter] (https://github.com/LiquoriceLabs/liquorice-config/wiki/Formatter#gsonconfigformatter)
2. [JacksonConfigFormatter] (https://github.com/LiquoriceLabs/liquorice-config/wiki/Formatter#jacksonconfigformatter)
3. [PassThroughConfigFormatter] (https://github.com/LiquoriceLabs/liquorice-config/wiki/Formatter#passthroughconfigformatter)

### A Note on JSON Processing

Yes, there are JSON Configuration Spaces built on top of multiple JSON processing libraries. Glossing over the fact libraries may have performance benefits for different file sizes, most of the time it doesn't make sense to have multiple libraries on your classpath for the same purpose, just because they're transitive. As such, we've provided implementations using some of the more common ones and recommend you depend on whichever of those libraries is already used by your project

### GsonConfigFormatter

```
localization.values={"country.name":"Canada","country.code":"CA","country.language":"EN"}
```

More legibly, so it's easier to follow along, that value is:

```json
{
  "country.name": "Canada",
  "country.code": "CA",
  "country.language": "EN"
}
```

So, we have ourselves a properties "file", but one where the values are actually in JSON format. We can deal with this in two ways, we can either accept the JSON as is and let something else post-process the JSON string, or we can do it ourselves through the use of embedding a GsonConfigFormatter.

```java
final ConfigFormatter configFormatter = new GsonConfigFormatter.Builder().build();
final ConfigSpace configSpace = new PropertiesFileConfigSpace.Builder()
    .withConfigFormatter(configFormatter)
    .withFileChannel(...)
    .build();

final Map<String, String> countries = configSpace.getObjectRequired("localization.values", Map.class);  // Will return a Map of all keys and values in the JSON
```

### JacksonConfigFormatter

```
localization.values={"country.name":"Canada","country.code":"CA","country.language":"EN"}
```

More legibly, so it's easier to follow along, that value is:

```json
{
  "country.name": "Canada",
  "country.code": "CA",
  "country.language": "EN"
}
```

So, we have ourselves a properties "file", but one where the values are actually in JSON format. We can deal with this in two ways, we can either accept the JSON as is and let something else post-process the JSON string, or we can do it ourselves through the use of embedding a JacksonConfigFormatter.

```java
final ConfigFormatter configFormatter = new JacksonConfigFormatter.Builder().build();
final ConfigSpace configSpace = new PropertiesFileConfigSpace.Builder()
    .withConfigFormatter(configFormatter)
    .withFileChannel(...)
    .build();

final Map<String, String> countries = configSpace.getObjectRequired("localization.values", Map.class);  // Will return a Map of all keys and values in the JSON
```

### PassThroughConfigFormatter

For all other formats, there's the PassThroughConfigFormatter. Consider this the as-is formatter, which will return exactly what it encounters, with no processing at all. Using our same example "file":

```
localization.values={"country.name":"Canada","country.code":"CA","country.language":"EN"}
```

More legibly, so it's easier to follow along, that value is:

```json
{
  "country.name": "Canada",
  "country.code": "CA",
  "country.language": "EN"
}
```

Here's how it can be read using the PassThroughConfigFormatter

```java
final ConfigFormatter configFormatter = new PassThroughConfigFormatter.Builder().build();
final ConfigSpace configSpace = new PropertiesFileConfigSpace.Builder()
    .withConfigFormatter(configFormatter)
    .withFileChannel(...)
    .build();

// Will cause an exception because the value isn't actually a serialized Java Map
final Map<String> countries = configSpace.getObjectRequired("localization.values", Map.class);

// Instead use this to get the raw string, then post-process using whatever makes you feel good
final String countries = configSpace.getObjectRequired("localization.values");
```
