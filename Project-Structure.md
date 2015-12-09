# Project Structure

Since Mobitile should be available for multiple platforms its code is divided by _Organisational Modules_ (not to confuse with _Functional Modules_ that described in [Functional Areas](Functional-Areas). Each such module is separate project in therms of Eclipse, or module in therms of Intellij IDEA:
 * `mobitile` - contains about 99% of code at this moment, implements all business logic and common solutions
 * `mobitile-assets` - contains sources for artwork such as theme skins and icons
 * `mobitile-mobile` - inherits `mobitile` and contains code specific for mobile platform
 * `mobitile-mobile-phone` - inherits `mobitile` and `mobitile-mobile` and contains code specific for _Phone_ mobile resolution such as screens and layouts.

assumed modules, that are not implemented yet:
 * `mobitile-mobile-tablet` - for _Tablet_ mobile resolution
 * `mobitile-desktop` - for desktops

Also there is a set of libraries that are not directly depending on Mobitile, but SHOULD or COULD be linked as module for compile time. All of them are described in [Dependencies](Dependencies) page.

## mobitile
Library module, this is base organisational module for the project, it implements all common functionality when other modules just adopt application for requirements of end platform. It has the follow structure:
```shell
mobitile
  +-ane # folder containing all AIR Native Extension used by project
  +-libs # contains dependencies as SWC files
  +-src # folder container for source code folders
    +-assets # contains files that should be packaged into application
    +-locale # contains localisation files
    +-main # contains source code
    +-test # contains tests for source code
    +-theme # contains code for theme such as skins or styles
    +-third # contains third-part dependencies as source code 
  metadata-binding.xml
  metadata-cairngorm-navigation.xml
  metadata-parsley-additional.xml
  metadata-parsley-core.xml
  metadata-spicelib-xml-mapping.xml
  mobitile.iml # Intellij IDEA's module settings file
```
The XML files in the root of module define additional compiler options usually custom metadata and should be passed to compiler through `-load-config+=` directive.

## mobitile-assets
Library module that contains artwork and design sources files and has next structure:
```shell
mobitile-assets
  +-assets # contains non-theme artwork such as icons for files
  +-theme # contains theme source files e.g. used for skins
  mobitile-assets.iml # Intellij IDEA's module settings file
```

## mobitile-mobile
Library module that contains classes that specific for mobile platforms and has next simple structure:
```shell
mobitile-mobile
  +-src # contains source code
  mobitile-mobile.iml # Intellij IDEA's module settings file
```

## mobitile-mobile-phone
Application module that used to build application for mobile _Phone_ devices. Has next structure:
```shell
mobitile-mobile-phone
  +-src # contains source code specific for Phone usual Screen implementations
  Default@2x.png
  Default-375w-667h@2x.png
  Default-375w-667h-Landscape@2x.png
  Default-414w-736h@3x.png
  Default-414w-736h-Landscape@3x.png
  Default-568h@2x.png
  Default-Landscape.png
  Default-Landscape@2x.png
  Default-Portrait.png
  Default-Portrait@2x.png
  Mobitile-app.xml # application descriptor for production
  Mobitile-app-adhoc.xml # application descriptor for adhoc distribution
  Mobitile-app-dev.xml # application descriptor for development releaase
  mobitile-mobile-phone.iml # Intellij IDEA's module settings file
```
The .PNG files follow iOS convention naming for splash screens and should be packaged into application.