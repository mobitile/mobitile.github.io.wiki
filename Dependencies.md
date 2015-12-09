As almost all projects MobiTile depends on the other libraries. There are three types of such libraries, first one includes libraries that were created separately on MobiTile and are used as is, e.g. starling or feathers (let's call them _Original Libraries_), seconds one includes libraries that were adopted to be compatible with MobiTile (let's call them _Adopted Libraries) and third type includes libraries that were created during working on MobiTile project (_Newcomer Libraries_).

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

This type also includes libraries used for unit-testing, but they are not used for application so we omitted them.

## Adopted Libraries
This set includes libraries that can not be used in MobiTile as is because of incompatibility with _Original Libraries_. 
 * `parsley-core` - `parsley-starling`
 * `cairngorm-navigation` - `cairngorm-navigation-feathers`
 * `cairngorm-navigation-parsley`


## Newcomer Libraries
 * `parsley-starling` - 
 * `cairngorm-navigation-feathers` - 
 * `pull-to-refresh` - 
 * `skein`
 * `socket.io-client.as3`