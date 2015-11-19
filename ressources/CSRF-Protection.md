# Protection CRSF - plugins compliance

See [CRSF](http://fr.wikipedia.org/wiki/Cross-site_request_forgery) definition on Wikipedia.


## Adding the security token

The security token must be present on all forms, regardless of location (front/, inc/, etc).
The next snippet should be used instead of HTML form closing tag : "\</form\>"

```php
Html::closeForm();
```

Ex : 
[appliances commit 191](https://forge.glpi-project.org/projects/appliances/repository/revisions/191/diff)

## All actions with POST

CRSF protection is applicable only for POST methods, so:

* No action form (update, deletion, add, etc) with method="get". Display or navigation forms are not affected
* No modification event can be triggered by a link

You can quickly replace links with this minimal form function: 

```
showMinimalForm(URL, button name, button label, array( key => value ), button option (Ex : Confirmation))
```

Ex:
```php
echo "<a href='front/foo.php?delete=1&id=15'>Delete</a>";
```

Become

```php
Html::showSimpleForm("front/foo.php", "delete", "Delete", array('id'=>15));
```

Ex : 
[appliances commit 192](https://forge.glpi-project.org/projects/appliances/repository/revisions/192/diff)

## GLPI Minimal version

Usage of new methods (closeForm, showMinimalForm, ...) requires GLPI >= 0.83.3

Ex: 
[appliances commit 191](https://forge.glpi-project.org/projects/appliances/repository/revisions/191/diff/trunk/setup.php)

## Core compliance declaration

When all you form of your plugin are fixed, declare the "csrf_compliant" hook.

```php
$PLUGIN_HOOKS['csrf_compliant']['appliances'] = true;
```

Ex : 
[appliances commit 193](https://forge.glpi-project.org/projects/appliances/repository/revisions/193/diff)

IMPORTANT: It's essential to add this hook in you plugin setup even if the plugin has no form. 
If not, the plugin is considered incompatible..

**En 0.83.3**: when only one plugin is not compliant, the full protection of all GLPI (core and plugins) is disabled.  
**En 0.84** : en discussion