# Dispatchers

Dispatchers are servers whose only job is to provide Instances which you then configure
and use to perform [[Scans]].

## New

Assuming you want to add a Dispatcher for a given department, you first need to log-in
to their server and start a Dispatcher:

    arachni_rpcd --address=192.168.0.7 --port=2222 --nickname=Jumbo-1

And then use that Dispatcher's info when creating one:

[![Dispatcher new](images/dispatchers/new.png)](images/dispatchers/new.png)

## View details

[![Dispatcher show](images/dispatchers/show.png)](images/dispatchers/show.png)

Shows you basic information about the selected Dispatcher.

## Index

[![Dispatcher index](images/dispatchers/index.png)](images/dispatchers/index.png)

This page lists all the available Dispatchers while also separating them in categories
facilitated by tabs:

* **Yours**: Lists Dispatchers which you've created which you can:
  * View details ([[images/shared/buttons/show.png]])
  * Edit ([[images/shared/buttons/edit.png]])
  * Delete ([[images/shared/buttons/delete.png]])
  * Share ([[images/shared/buttons/share.png]])
* **Shared**: Dispatchers created by others and shared with you.
  * View details ([[images/shared/buttons/show.png]])
* **Global**: Lists Dispatchers which have been set to be globally accessible to every user,
  by their owner.
  * View details ([[images/shared/buttons/show.png]])
* **Other's**: Priviledged tab, visible to administrators only, showing all Dispatchers which
  are neither yours nor shared with you.

## Grid
