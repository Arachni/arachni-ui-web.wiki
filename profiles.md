# Profiles

* [Import](#Import)
* [Export](#Export)
* [Index](#Index)
  * [Global](#Index-Global)

## <a name='Import' href='#Import'>Import</a>

[![Profile importing](images/profiles/import.png)](images/profiles/import.png)

The _Import profile_ dialog allows you to import an exported Profile into the system and also gives you a chance to perform last minute changes before saving it.

## <a name='Export' href='#Export'>Export</a>

[![Profile exporting](images/profiles/export.png)](images/profiles/export.png)

The profile exporting dropdown allows you to export the selected Profile in plaintext YAML and JSON formats,
ready to be stored in the Configuration Management System of your choice.

In addition, the exported YAML format can also be used with the command-line scanner utility.

## <a name='Index' href='#Index'>Index</a>

[![Profile index](images/profiles/index.png)](images/profiles/index.png)

This page lists all the available Scan configuration Profiles while also separating them in
categories facilitated by tabs:

* **Yours**: Lists Profiles which you've created which you can:
  * View details ([[images/shared/buttons/show.png]])
  * Edit ([[images/shared/buttons/edit.png]])
  * Copy ([[images/shared/buttons/copy.png]])
  * Delete ([[images/shared/buttons/delete.png]])
  * Export ([[images/shared/buttons/export.png]])
  * Share ([[images/shared/buttons/share.png]])
* **Shared**: Profiles created by others and shared with you.
  * View details ([[images/shared/buttons/show.png]])
  * Copy ([[images/shared/buttons/copy.png]])
  * Export ([[images/shared/buttons/export.png]])
* **Global**: Lists Profiles which have been set to be globally accessible to every user,
  by their owner.
  * View details ([[images/shared/buttons/show.png]])
  * Copy ([[images/shared/buttons/copy.png]])
  * Export ([[images/shared/buttons/export.png]])
* **Other's**: Privileged tab, visible to administrators only, showing all Profiles which
  are neither yours nor shared with you.

### <a name='Index-Global' href='#Index-Global'>Global</a>

[![Profile index](images/profiles/index_global.png)](images/profiles/index_global.png)

Global Profiles are accessible to every user in the system and from that group can be selected
the _Default_ system profile. The _Default_ profile is set by the administrator will be
preselected for every Scan.
