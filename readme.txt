=== Theme Grep by BoldGrid ===
Contributors: boldgrid, imh_brad
Tags: check, checker, coding standards, theme, tool
Requires at least: 4.1
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.1
License: GPLv2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html

No longer receiving updates, security patches, or new development. Support for active customers remains through Friday, February 12, 2027.

== Description ==

Theme Grep by BoldGrid will no longer receive updates, security patches, or new development. Existing installs may continue to function, but compatibility with newer versions of WordPress may degrade over time. Support for active customers remains available through Friday, February 12, 2027. On that date, this product and related services will be shut down, and product support will end.

Theme Grep is a plugin designed to help review WordPress themes. While Theme Check and Theme Sniffer are designed to find specific issues, Theme Grep was built to help automate some of the searches (greps) used to "snoop around" the theme's code.

== Installation ==

1. Upload `boldgrid-theme-grep.php` to the `/wp-content/plugins/` directory
1. Activate the plugin through the 'Plugins' menu in WordPress

== Upgrade Notice ==

= 1.0.1 =
This is the final release. Theme Grep will no longer receive updates, security patches, or new development. Support for active customers remains available through Friday, February 12, 2027. On that date, product support will end.

== Changelog ==

= 1.0.1 =

Release date: December 22nd, 2026

* Notice: Added a dismissible admin notice that development and support for this product are ending.
* Update: Added the end-of-life notice to the plugin readme and upgrade notice.
* Update: The minimum supported PHP version is now 7.4.
* Update: Tested up to WordPress 7.2.
* Bug Fix: Avoid a PHP 8.1+ deprecation notice when a grep returns no results.
* Bug Fix: Avoid a fatal error on PHP 8 when the shell_exec function is disabled.

= 1.0.0 =

Release date: July 9th, 2019

* Initial release.
