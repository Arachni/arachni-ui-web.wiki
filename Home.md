Welcome to the wiki of [Arachni](http://arachni-scanner.com)'s [Web User Interface](https://github.com/Arachni/arachni-ui-web)!

## Default credentials

If you've downloaded one of the packages, the default credentials can be found in the
included `README` file.

If you're working with the source code, the credentials can be found in `db/seeds.rb`.

**Administrator account**

E-mail: `admin@admin.admin`<br/>
Password: `administrator`

**Regular user account**

E-mail: `user@user.user`<br/>
Password: `regular_user`

## Setup

### [[Database]]

Instructions for configuring the interface to work with an external Postgres database server
or switching back to the default SQLite3 setup.

## [[Upgrading]]

Instructions for upgrading to a newer version of Arachni and importing existing data and
configuration to the new package.

## Interface

Each section of the web interface is documented individually:

### [[Home | Dashboard]]

The Home page serves as a very simple dashboard showing you a basic graph
with the progression of issues discovered per scan.

It also shows notifications about things you're involved in (like scans,
issues, profiles etc.) as well as a list with your own activities to help jog
your memory.

### [[Scans]]

Allows you to start and manage scans, overview the status/progress of active ones and
review finished ones. It also lets you share scans with other users and groups.

### [[Profiles]]

Allows you to create, manage and share scan configuration profiles.

### [[Dispatchers]]

Dispatchers are remote agents which provide you with scanner Instances, those Instances
are the entities that actually perform the scans.

This page allows you to overview and manage those agents.

### [[Users]]

Allows you to see your fellow users and even manage them, provided you've got the required
permissions.

### [[Settings]]

Allows you to tweak the available options of the interface, mainly enforcing
restrictions on what/how scans can be performed.
