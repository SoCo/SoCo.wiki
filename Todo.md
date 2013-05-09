This page contains a list of desired work items/features for the SoCo library. Some of these items are already in development. For these items the table below will show the status and the names of the people working on it, which you can contact if you wish to help with it. For the items without any progress fell free to start working on it.

# ToDo

The possible statuses are: "Not started", "In progress", "Needs advice", "In review", "Done" and "Mixed". where any of these can be a link. E.g. the "Mixed" status will commonly be used for an item with many sub items, where the status of each of the individual sub-items are listed in a section below and the "Needs advice" status will refer to an issue.

## General

Item       | Description                                 | Status                   | Contributor
---------- | ------------------------------------------- | ------------------------ | --------------
Exceptions | Raise custom SoCo exceptions on UPnP errors | [In review](https://github.com/SoCo/SoCo/pull/10) | [stefankoegl](https://github.com/stefankoegl)
Unit tests | Implement unit tests for all methods        | [Mixed](ToDo#unit-tests) | [KennethNielsen](https://github.com/KennethNielsen)
Code style | Adhere to code style guidelines             | [Mixed](ToDo#code-style) | N/A
Music library support | Implement music library support  | Not started              | N/A   

## Music service plugins

Item       | Description                                 | Status                   | Contributor
---------- | ------------------------------------------- | ------------------------ | --------------
Pandora    | Implement support for the service           | In progress              | [scottgwaters](https://github.com/scottgwaters)
Spotify    | Implement support for the service           | Not started              | N/A
WiMP       | Implement support for the service           | Not started              | N/A

## Unit tests

## Code style

File                | Style check(s) | Status    | Contributor
------------------- | -------------- | --------- | -------------
__init__.py         | N/A            | N/A       | N/A
core.py             | pep8           | [In review](https://github.com/SoCo/SoCo/pull/9) | [daubman](https://github.com/daubman)
plugins/__init__.py | N/A            | N/A       | N/A
plugins/example.py  | N/A            | N/A       | N/A
