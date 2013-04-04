# Dispatchers

* [New](#New)
* [Details](#Details)
* [Index](#Index)
  * [Global](#Index-Global)
* [Grid](#Grid)
  * [New](#Grid-New)
  * [Details](#Grid-Details)
  * [Index](#Grid-Index)

Dispatchers are servers whose only job is to provide Instances which you then configure
and use to perform [[Scans]].

## <a id="New" href="#New">New</a>

Assuming you want to add a Dispatcher for a given department, you first need to log-in
to their server and start a Dispatcher:

    arachni_rpcd --address=192.168.0.7 --port=2222 --nickname=Jumbo-1

And then use that Dispatcher's info when creating one:

[![Dispatcher new](images/dispatchers/new.png)](images/dispatchers/new.png)

## <a id="Details" href="#Details">Details</a>

[![Dispatcher show](images/dispatchers/show.png)](images/dispatchers/show.png)

Shows you basic information about the selected Dispatcher.

## <a id="Index" href="#Index">Index</a>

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

## <a id="Grid" href="#Grid">Grid</a>

A Grid is comprised by many Dispatchers and can be used to perform super-fast
[Scans](#New-scan-Advanced-options-Type-High-Performance-grid).

The way this works is by virtually combining the bandwidth pipes of many different Dispatcher
to perform a single scan. However, for that to work you will need to specify pipe identifiers
for each grid member and also network them together -- the latter is handled automatically.

To give you a better idea, let's build a fake Grid on `localhost`:

    arachni_rpcd --pipe-id="Pipe 1" --nickname="My first Dispatcher" --port=3333
    arachni_rpcd --pipe-id="Pipe 2" --nickname="My second Dispatcher" --port=4444 --neighbour=localhost:3333
    arachni_rpcd --pipe-id="Pipe 3" --nickname="My third Dispatcher" --port=5555 --neighbour=localhost:4444

<em>(For more information, see the Framework wiki page on [Dispatchers](https://github.com/Arachni/arachni/wiki/RPC-server).)</em>

### <a id="Grid-New" href="#Grid-New">New</a>

Add _any_ of these Dispatchers to the web interface and all its neighbours will be pulled in as well.

[![Dispatcher new grid](images/dispatchers/new_grid.png)](images/dispatchers/new_grid.png)

### <a id="Grid-Details" href="#Grid-Details">Details</a>

[![Dispatcher show grid](images/dispatchers/show_grid.png)](images/dispatchers/show_grid.png)

As you can see, the _Grid member?_ and _Neighbours_ information is different this time.

### <a id="Grid-Index" href="#Grid-Index">Index</a>

[![Dispatcher index grid](images/dispatchers/index_grid.png)](images/dispatchers/index_grid.png)

As the screenshot shows, the neighbouring Dispatchers of the grid member we added have been automatically added as well.


