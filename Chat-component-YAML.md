DEPRECATED

You should use adventure minimessage instead: https://docs.adventure.kyori.net/minimessage.html

## Example

```yaml
message:
  - text: 'Hello, '
    color: WHITE
    bold: true
    run_command: 'say hello'
  - text: 'World!'
    color: AQUA
    bold: true
    italic: true
    url: https://maps.google.com
```

## Options
| name | value |
| ---- | ----- |
| hover | hover text (string)
| url | url (string)
| run_command | command (string)
| suggest_command | command (string)
| color | [chatcolor](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/ChatColor.html) (string)
| hex_color | 1.16+ hex color (no #)
| bold | boolean
| underlined | boolean
| italic | boolean
| obfuscated | boolean
| insert / chat_append | string

## Developers
Use the API in your own plugin: https://github.com/Derkades/Derkutils/blob/master/src/xyz/derkades/derkutils/bukkit/Chat.java

