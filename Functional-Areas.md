## Overview

All code base of Mobitile application separated into independent modules called _Functional Areas_. As described in [Cairngrom 3 Guidelines](http://sourceforge.net/adobe/cairngorm/wiki/CreatingFunctionalAreas/):

> A functional area is essentially a part of an application that serves a specific purpose for the user.

Each functional are incapsulated in its own package, for example `com.mobitile.albums` package contains all functionality related to albums and is _Albums_ functional area. 

Functional area following [Layered Architecture](layered-architecture) divided on architectural layers incapsulated in four possible packages:
 * `com.mobitile.albums.application`
 * `com.mobitile.albums.domain`
 * `com.mobitile.albums.presentation`
 * `com.mobitile.albums.infrastructure`

Also each functional area contains `Config.as` class in its root package (e.g. `com.mobitile.albums.ConfigAlbums.as`) that provides [Inversion Of Control Container](https://en.wikipedia.org/wiki/Inversion_of_control) with instances that should be available for [Injection](https://en.wikipedia.org/wiki/Dependency_injection). Also it declares commands and interceptors, that more related to [Parsley Framework](parsley-framework).

### Functional Areas in MobiTile

MobiTile 1.5 contains next functional areas:

* **albums** - working with albums
* **auth** - authentication and authorization
* **contacts** - working with contacts on the server and device sides
* **core** - this is special functional are that shares code with others
* **diary** - working with diary
* **incomings** - incoming messages
* **index** - dashboard screen
* **messenger** - chat and other messaging functionality 
* **profile** - current user profile
* **settings** - current user settings
* **showcase** - slides for first launch
* **social** - working with social networks and feeds
* **storages** - working with storages
* **wizard** - helps setup application

### Core Functional Area
TBD