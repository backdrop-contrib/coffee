# Coffee

The Coffee module helps you to navigate through the Backdrop admin faster,
inspired by Alfred and Spotlight (OS X).

## Installation

- Install this module using the [official Backdrop CMS instructions](https://backdropcms.org/guide/modules).

## Configuration and Usage

By default the management menu is included in the results. Go to the config page
at **admin/config/user-interface/coffee** to select other menus.

Toggle Coffee using the keyboard shortcut `alt + D`
(`alt + shift + D` in Opera, `alt + ctrl + D` in Windows Internet Explorer).

Type the first few characters of the task that you want to perform. Coffee
will try to find the right result in as less characters as possible.
For example, if you want to go the the Appearance admin page, type ap and
just hit enter.

If your search query returns multiple results, you can use the arrow up/down
keys to choose the one you were looking for.

This will work for all Backdrop admin pages.

If the Devel module is installed it will also look for items that Devel
generates. For example; type 'clear' to get **devel/cache/clear** as result.

### Coffee commands

Coffee provides default commands that you can use.

`:add`
Rapidly add a node of a specific content type.

### Coffee hooks

You can define your own commands in your module with `hook_coffee_commands()`,
see `coffee.api.php` for further documentation.

More details may be found (or contributed to) in the [Wiki](https://github.com/backdrop-contrib/coffee/issues)

## Issues

Bugs and Feature requests should be reported in the [Issue Queue](https://github.com/backdrop-contrib/coffee/issues)

## Maintainers

- [Laryn Kragt Bakker](https://github.com/laryn)
- Collaboration and co-maintainers welcome!

## Credits

This module is based on the Coffee module for Drupal, originally written and maintained by a large number of contributors, including:

- [Michael Mol 'michaelmol'](http://drupal.org/user/919186)
- [Alli Price 'heylookalive'](http://drupal.org/user/431193)
- [Maarten Verbaarschot 'maartenverbaarschot'](http://drupal.org/user/1305466)

Ported to Backdrop by:

- [biolithic](https://github.com/biolithic)

LICENSE
-------

This project is GPL v2 software. See the LICENSE.txt file in this directory for complete text.
