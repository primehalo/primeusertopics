# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [1.1.7] - 2026-12-22
### Changed
- Used the core.memberlist_view_profile event so the profile link is only set on the profile page, not for every member on member lists and group pages
- Only output the "Your topics" script for registered users with search permission (not for bots)
- Hide the topic links whenever the core search links are hidden (search disabled or no search permission)
- Removed a stray closing </li> tag from the subsilver2 template
- Fixed PHPDoc types in the event listener and updated the README for phpBB 3.1 to 3.3

## [1.1.6] - 2026-12-14
### Changed
- Fixed the quick links and UCP "Your topics" links not appearing when the session ID is in the URL (cookies disabled)
- Fixed the quick links "Your topics" link getting a literal "&amp;sid" when the session ID is in the URL
- Added an upper bound to the phpBB version constraint (<4.0.0@dev)

## [1.1.5] - 2020-07-07
### Changed
- Fixed the ampersand in the User Topics link found in the page header menu and in the main page of the UCP.

## [1.1.4] - 2020-05-29
### Added
- Russian translation

## [1.1.3] - 2018-05-16
### Added
- Added French and Spanish (formal & casual) translations

## [1.1.2] - 2018-05-12
### Changed
- Changed the L_ prefix to LA_ for language values used in JavaScript so they get properly escaped
- Used a simple replace method for changing '&amp;' back to '&' rather than the textarea value method

## [1.1.1] - 2018-04-24
### Changed
- Updated the JQuery code to make the extension backwards compatible with phpBB 3.1's prosilver style

## [1.1.0] - 2018-04-23
### Added
- CHANGELOG.md, license.txt, and README.md files
- subsilver2 support

### Changed
- Updated for phpBB 3.2
- Combined the JavaScript into a single HTML file: overall_footer_after.html
- Used JQuery to simplify the JavaScript
- Changed the styles subfolder from 'all' to 'prosilver'
- Changed the wording "Search your topics" to "Show your topics" to keep it consistent with phpBB 3.2's wording
- Used service containers instead of global variables in the listener.php file

### Removed
- The three HTML files that previously held the needed JavaScript code: memberlist_view_user_statistics_after.html, navbar_header_quick_links_after.html, overall_footer_content_after.html

## [1.0.0] - 2014-12-15
- First release for phpBB 3.1, ported from the Prime Links extension for phpBB 3.0