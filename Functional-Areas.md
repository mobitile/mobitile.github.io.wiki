All code base of Mobitile application separated into independent modules called _Functional Areas_. As described in [Cairngrom 3 Guidelines](http://sourceforge.net/adobe/cairngorm/wiki/CreatingFunctionalAreas/):

> A functional area is essentially a part of an application that serves a specific purpose for the user.

Each functional are incapsulated in its own package, for example `com.mobitile.albums` package incapsulates all functionality related to albums and is _Albums_ functional area. 

Functional area following [Layered Architecture](http://sourceforge.net/adobe/cairngorm/wiki/LayeredArchitecture/) divided on architectural layers incapsulated in four possible packages:
 * `com.mobitile.albums.application`
 * `com.mobitile.albums.domain`
 * `com.mobitile.albums.presentation`
 * `com.mobitile.albums.infrastructure`

Also each functional area contains `Config.as` class in its root package (e.g. `com.mobitile.albums.ConfigAlbums.as) that provides [Inversion Of Control Container](https://en.wikipedia.org/wiki/Inversion_of_control) with instances that should be available for [Injection](https://en.wikipedia.org/wiki/Dependency_injection). Also it declares commands and interceptors, that more related to [Parsley Framework](parsley-framework).