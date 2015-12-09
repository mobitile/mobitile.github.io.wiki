# Project Structure

Since Mobitile should be available for multiple platforms its code is divided by _Organisational Modules_ (not to confuse with _Functional Modules_). Each such module is separate project in therms of Eclipse, or module in therms of Intellij IDEA:
 * `mobitile` - contains about 99% of code at this moment, implements all business logic and common solutions
 * `mobitile-assets` - contains sources for artwork such as theme skins and icons
 * `mobitile-mobile` - inherits `mobitile` and contains code specific for mobile platform
 * `mobitile-mobile-phone` - inherits `mobitile` and `mobitile-mobile` and contains code specific for _Phone_ mobile resolution such as screens and layouts.

assumed modules, that are not implemented yet:
 * `mobitile-mobile-tablet` - for _Tablet_ mobile resolution
 * `mobitile-desktop` - for desktops

## mobitile
This is base organisational module for the project, it implements all common functionality when other modules just adopt application for requirements of end platform. It has the follow structure:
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
  mobitile.iml # Intellij IDEA's project file
```
The XML files in the root of module define additional compiler options usually custom metadata and should be passed to compiler through `-load-config+=` directive.

## mobitile-assets
Contains artwork and design sources files and has next structure:
```shell
mobitile-assets
  +-assets # contains non-theme artwork such as icons for files
  +-theme # contains theme source files e.g. used for skins
  mobitile-assets.iml # Intellij IDEA's project file
```

## mobitile-mobile
Contains classes that specific for mobile platforms and has next simple structure:
mobitile-mobile
  +-src
  mobitile-mobile.iml