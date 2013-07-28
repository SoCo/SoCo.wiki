This page contains a list of desired work items/features for the SoCo library. Some of these items are already in development. For these items the table below will show the status and the names of the people working on it, which you can contact if you wish to help with it. For the items without any progress fell free to start working on it.

# ToDo

The possible statuses are: "Not started", "In progress", "Needs advice", "In review", "Done" and "Mixed". where any of these can be a link. E.g. the "Mixed" status will commonly be used for an item with many sub items, where the status of each of the individual sub-items are listed in a section below and the "Needs advice" status will refer to an issue.

## General

Item       | Description                                 | Status                   | Contributor
---------- | ------------------------------------------- | ------------------------ | --------------
Data stucture classes | Implement classes for all data structure | Not started      | N/A
Unit tests | Implement unit tests for all methods        | [Mixed](ToDo#unit-tests) | [KennethNielsen](https://github.com/KennethNielsen)
Code style | Adhere to code style guidelines             | [Mixed](ToDo#code-style) | N/A
Music library support | Implement music library support  | DONE                     | [KennethNielsen](https://github.com/KennethNielsen)
Exceptions | Raise custom SoCo exceptions on UPnP errors | DONE                     | [stefankoegl](https://github.com/stefankoegl)

## Music service plugins

Item       | Description                                 | Status                   | Contributor
---------- | ------------------------------------------- | ------------------------ | --------------
Pandora    | Implement support for the service           | In progress              | [scottgwaters](https://github.com/scottgwaters)
Spotify    | Implement support for the service           | Not started              | N/A
WiMP       | Implement support for the service           | Not started              | N/A

## Unit tests

This section is used for detailed status on the implementation of unit tests for all the methods in SoCo.

### Class: SoCo

Method | Status
------ | ------
treble | In progress
remove_from_queue | In progress
mute | In progress
set_play_mode | Not started
seek | Not started
previous | Not started
get_speaker_info | In progress
pause | In progress
get_speakers_ip | Not started
status_light | Not started
switch_to_line_in | Not started
unjoin | Not started
get_current_transport_info | In progress
next | Not started
get_favorite_radio_shows | Not started
__get_radio_favorites | Not started
play_from_queue | Not started
get_queue | In progress
clear_queue | Not started
__send_command | Not started
play | In progress
bass | In progress
get_current_track_info | In progress
stop | In progress
set_player_name | Not started
volume | In progress
__parse_error | Not started
get_favorite_radio_stations | Not started
join | Not started
add_to_queue | In progress
partymode | Not started
set_loudness | Not started
play_uri | Not started

## Code style

File                | Style check(s) | Status    | Contributor
------------------- | -------------- | --------- | -------------
__init__.py         | N/A            | N/A       | N/A
core.py             | pep8           | [In review](https://github.com/SoCo/SoCo/pull/9) | [daubman](https://github.com/daubman)
plugins/__init__.py | N/A            | N/A       | N/A
plugins/example.py  | N/A            | N/A       | N/A