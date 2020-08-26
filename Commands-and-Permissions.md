# Commands
**<a href="https://github.com/dniym/IllegalStack/wiki/inGameConfig">/Istack protections</a>**  _-Shows the status and allows configuration of all Protections_

**/Istack toggle <protection>** _-Allows you to toggle a protection on/off by name_

**/Istack reload** _-Reloads the config.yml file (only ever needed if you edit config.yml with a text editor)_

# Permissions
**All permissions for this plugin default to OP, to give your lower staff access to them grant them permissions from the list below.**

```   
  illegalstack.admin:
    description: Allows users to use the /istack protections command
    default: op
  illegalstack.help:
    description: Allows users with this perm to use the /istack command
    default: op
  illegalstack.notify:
    description: Allows users with this perm to receive in game notifications of offenses
    default: op
  illegalstack.overstack:
    description: Any player given this permission will be allowed to have specific 
      overstacked whitelisted items (GroupStack[ <MATERIAL_NAME1>,<MATERIAL_NAME2> ])
    default: op
  illegalstack.enchantbypass:
    description: Allows users with this perm to have items that break the vanilla enchant limits  NOTE: Requires the following option to be turned on in the config:  Exploits.Enchants.AllowBypass: true.
    default: op
  illegalstack.removeitemsoftypebypass:
    description: Allows users with this perm to bypass the RemoveItemsOfType check.
    default: false
```