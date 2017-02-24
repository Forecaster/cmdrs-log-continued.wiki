### Changelog

#### Beta 0.6.1
* [Change] When saving after editing a journal entry the time is now not updated if the time stamp cannot be parsed.
* [Change] The title field now displays "Log Entry" when empty instead of "Title" since that is the default title.

#### Beta 0.6
* [New] Commanders Journal
* [New] Date format setting (see [wiki page](https://github.com/Forecaster/cmdrs-log-continued/wiki/Date-Format) about formatting)
* [New] Use in-game year setting

#### Beta 0.5.1
* [New] Confirmation dialog when deleting systems/stations
* [New] Settings for disabling confirmation dialog for deleting systems/stations (Defaults to enabled)
* [Fix] System/station list contents not scrollable

#### Beta 0.5
* [New] Controlling faction field in station info
* [New] Display icons next to systems and stations (for stations depending on type)
* [New] If application is updated and default_commodities and default_presets files are older than the build-in data, they will be updated
* [New] First character of system and station names are colored by the controlling faction in the station list
* [New] Add categories to settings menu
* [New] Allow binding hotkeys to setting commodity status and navigating the commodity list
* [New] The ability to delete systems and stations
* [New] Add button for pinning commodity window on-top
* [Change] Split commodities.json and presets.json into default and user files, to allow auto-updating without overwriting user overrides/additions
* [Change] Replace old station list with new tree-type list, systems and stations are separate entities
* [Change] Only display name of selected system or station, instead of System > Station
* [Change] Internal restructuring
* [Change] Do not write entire settings object to file now only saves values, and only if non-default
* [Change] Turned settings button into an icon next to info button
* [Fix] Commodity window not working at all
* [Fix] Settings 'Play Intro', 'Close Add System Dialog...' and 'Auto Update Station List' not actually saving the new state

#### Beta 0.4
* [New] Display name of selected station above detail panel
* [New] Selected station is highlighted in the station list
* [New] Clicking empty space in station list de-selects the current station
* [Change] Anchor station details panel to the right
* [Change] Station list re-sizes to fill space when window is re-sized
* [Change] Removed "Hide Info" and "Hide Services" buttons (They were barely noticable anyway and not very useful)
* [Change] Details and service inputs are disabled when no station is selected

#### Beta 0.3
* [New] Planetary Outpost to port_types with a max size of 3
* [New] Water under Chemicals
* [Change] "Corporate State" government to "Corporate" in presets
* [Fix] services not saving