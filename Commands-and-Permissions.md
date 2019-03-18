### Commands:
  # /mob spawn:
    description: Spawn entity
    aliases: ["mob"]
    usage: "/mob spawn <entity> [opt:player]"
    permission: mobplugin.command
  # /mob removeall:
    description: Remove all living mobs and animals
    aliases: ["removeall"]
    usage: "/mob removeall"
    permission: mobplugin.command
  # /mob removeitems:
    description: Remove all items from ground
    aliases: ["removeitems"]
    usage: "/mob removeitems"
    permission: mobplugin.command

NOTICE: Entity names are case sensitive! There is no _ in entity names. Example: Pig or PolarBear

### Permissions:
  # mobplugin.command:
    description: "Permission to use all MobPlugin commands"
    default: op