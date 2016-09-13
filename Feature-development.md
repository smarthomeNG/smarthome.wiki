#Introduction  - aka: What's this page about?
This page is intented to collect ideas for upcoming features and todos for improvements or neccessary fixes in the current implementation.

This list is not a list of actual features or a list of features that can be taken for granted in upcoming releases.
Individual items from this list might be taken over to the issue tracker for planning, further discussion and implementation.

Please feel free to take over one of this items to the issue-tracker, **but only if you take care of the implementation and/or at least contribute to it.**
##New Features
###Core
- Generic REST API for generic interfacing with other applications (i.e. Visualisations)
- multiple instances
- Alias names for items for a more detailed structuring and different building views
- support for multi-line items in item.conf for better readability
- relative item paths
- item templates for plugins
- Multihost Modus
- health check with notification
- fail over
- Information about updates and starting it for SmarthomeNG (and maybe others like visu, python, linux, ...) over website from backend-plugin (One-Click-Update)

###Plugins
- user management for external access (i.e. visus)
- REST Plugin (might also be a core feature)
- develop a [Blockly-Plugin](https://github.com/google/blockly) with integrated HTTP-Server for user friendly logic engine development
- Ping Plugin
- Geofency http://www.geofency.com/
- Owntracks
- yr yr.no 
- Deutsche Bahn - departure time of the next for the given connection
- system monitoring - https://nicolargo.github.io/glances/ 
- Raspberry GPIO Plugin (in development)
- Z-Wave
- ZigBee
- FS20
- wetter.at

##Changes
###Core
- Migration to database backend other than sqlite
  - evaluation of influxDB 
- Refactoring of logging mechanisms
 - per-plugin logger configuration
 - change log-level during run-time
  - on-the-fly logger creation from inside of logics
- improved CLI with more interactive features 
 - core changes neccessary! 
 - changes to the plugin interface
- reloading of items and/or item parts during runtime

###Plugins
- influxDB as a possible replacement for sqlite
- Improved generation mechanisms for smartVISU pages
 - i.e. generation of different widgets

##Tools
- Item designer

##Documentation
- Code documentation for core and libs with SPHINX: http://www.sphinx-doc.org/en/stable/index.html
- Own Homepage for SmarthomeNG