As almost all projects MobiTile depends on the other libraries. There are three types of such libraries, first one includes libraries that were created separately on MobiTile and are used as is, e.g. starling or feathers (let's call them _Original Libraries_), seconds one includes libraries that were adopted to be compatible with MobiTile (let's call them _Adopted Libraries_) and third type includes libraries that were created during working on MobiTile project (_Newcomer Libraries_).

The project settings of MobiTile assume that some of these libraries are linked as module in compile time. It means that the source code of such library should be downloaded and the library is added as module into project. Each such library in this page marked as _SHOULD be linked as module in compile time_, some other libraries _COULD be linked as module in compile time_ but it is not necessary.

For MobiTile project some of these libraries should be linked as module in compile-

## Original Libraries
The libraries of this type are compatible with MobiTile and used as is.
 * [starling](http://gamua.com/starling/) - 2D Engine built on Stage3D, COULD be linked as module in compile time. 
 * [feathers](http://feathersui.com/) - component framework built on Starling, COULD be linked as module in compile time
 * [actionscript-oauth2](https://github.com/charlesbihis/actionscript-oauth2) - OAuth2 implementation for AS3, COULD be linked as module
 * [as3corelib](https://github.com/mikechambers/as3corelib) - AS3 utilities
 * [as3commons-logging](https://code.google.com/p/as3-commons/) - used to setup logging for `actionscript-oauth2`
 * [promises-as3](https://github.com/CodeCatalyst/promise-as3) - Promises/A+ implementation for AS3, COULD be linked as module in compile time
 * [jpegencoder](http://last.instinct.se/graphics-and-effects/using-the-fast-asynchronous-alchemy-jpeg-encoder-in-flash/640) - library for encoding images as JPEG
 * [ycanvas asd ycanvas-map](https://github.com/jozefchutka/YCanvas) - tile rendere library, used for maps
 * [spicelib-commands](https://github.com/rozd-spicefactory/spicelib-commands) - commands library used by Parsley Framework, SHOULD be linked as module during compile time
 * [spicelib-logging](https://github.com/rozd-spicefactory/spicelib-logging) - logging library used by Parsley Framework, SHOULD be linked as module during compile time
 * [spicelib-reflect](https://github.com/rozd-spicefactory/spicelib-reflect) - reflection library used by Parsley Framework, SHOULD be linked as module during compile time
 * [spicelib-util](https://github.com/rozd-spicefactory/spicelib-util) - utilities used by Parsley Framework, SHOULD be linked as module during compile time
 * [spicelib-xml-mapper](https://github.com/rozd-spicefactory/spicelib-commands) - custom XML serialisation, used by Parsley Framework, SHOULD be linked as module during compile time
 * [cairngorm-navigation-parsley](https://github.com/rozd-cairngorm/cairngorm-navigation-parsley) - integrates `cairngorm-navigation` library with Parsley Framework, SHOULD be linked as module during compile time

This type also includes libraries used for unit-testing, but they are not used for application so we omitted them.

## Adopted Libraries
This set includes libraries that could not be used in MobiTile as is because of incompatibility with _Original Libraries_, almost because of Starling's `Event` and `DisplayObject` replacements. The next list contains theirs fixed versions:
 * [parsley-core](https://github.com/rozd-spicefactory/parsley-core) - core implementation for Parsley Framework, it works with `parsley-starling`, SHOULD be linked as module during compile time
 * [cairngorm-navigation](https://github.com/rozd-cairngorm/cairngorm-navigation) - application navigation library, it works with `cairngorm-navigation-feathers`, SHOULD be linked as module during compile time

## Newcomer Libraries
 * [parsley-starling](https://github.com/rozd-spicefactory/parsley-starling) - adds support for Parsley Framework for Starling-based projects, SHOULD be linked as module during compile time
 * [cairngorm-navigation-feathers] - adds support for Cairngorm Navigation library for Feathers-based applications, SHOULD be linked as module during compile time
 * [pull-to-refresh](https://github.com/rozd/pull-to-refresh) - Pull-to-Refersh and Infinity scrolling list for Feathers, SHOULD be linked as module during compile time
 * [skein](https://github.com/skeinlib) - set of various libraries that provides various routines such as binding, validation, http-communication, localisation, and some other utils, SHOULD be linked as module during compile time
 * [socket.io-client.as3](https://github.com/rozd/socket.io-client.as3) - socket.io 1.0 implementation for AS3, SHOULD be linked as module during compile time