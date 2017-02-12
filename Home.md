What is Liquorice Config?
=========================

Configuration management can be a pain. Many properties across many files, which sometimes get commit into the code repository and packaged in the application itself. Even worse, what happens when you need to update configuration? Shut down the app? No. Liquorice Config is a library providing applications with a dynamically updating configuration management system. Create your properties once, away from your code, change them as necessary - both inside and outside of code - and get those updates immediately.

Logical Components
==================

A Liquorice Config system is made of two main components: Configuration Spaces and Formatters.

## Configuration Space

Configuration Spaces are all about _where_ your configuration information is stored, whether that's in memory, in a file, in a database, or something else entirely. See [Configuration Space] (https://github.com/LiquoriceLabs/liquorice-config/wiki/Configuration-Space) for more details.

## Formatter

Formatters are all about _how_ your configuration is stored within a Configuration Space, whether that's as plaintext, JSON, XML, or something else entirely. See [Formatter] (https://github.com/LiquoriceLabs/liquorice-config/wiki/Formatter) for more details.
