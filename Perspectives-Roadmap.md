This page outlines the plans for Perspectives development, both short-term and long-term. It will be updated whenever features are completed or plans change.

Most minor features and fixes are tracked using GitHub Issues. This page is meant to simply collect and group the overall state of current issues to show our current priorities.

Questions, comments, and suggestions about the Perspectives Roadmap should be [sent to the mailing list](https://groups.google.com/group/perspectives-dev).


# Current short-term priorities

1. [GH 143](https://github.com/danwent/Perspectives/issues/143) Fix getRecentBadCerts behaviour
2. [GHS 45](https://github.com/danwent/Perspectives-Server/issues/45) Scanner refactoring. Multipe issues that need fixing.
  1. This would be much easier and faster if we refactored the scanner component so it was easier to test
3. [GHS 30](https://github.com/danwent/Perspectives-Server/issues/30) Extract certificate data to separate database table. This is required to keep our database sizes sane, especially if we will be storing more than one type of certificate fingerprint
4. [GHS 22](https://github.com/danwent/Perspectives-Server/issues/22) Fix server to display use SHA256 hashes
	1. Add a database field to store SHA256 hashes
	2. Have the scanner begin calculating and both storing both hashes
	3. Set a new way to request the SHA256 hash type when asking a server for info
5. Upgrade existing servers to use the new hash code. Let them begin gathering data.
    
    Upgrading the heroku notaries will be easier. Upgrading the aws notaries will be more difficult, and they will have to go through two schema upgrades (2.x -> 3.0, and 3.0 -> newest).
6. [GH 149](https://github.com/danwent/Perspectives/issues/149) Client support for SHA256 hashes.


# Medium-term

Medium-term items are not listed in any particular priority.

* [GHS 46](https://github.com/danwent/Perspectives-Server/issues/46) Make default notaries more responsive/set up nginx proxies on default notaries
* [GHS 19](https://github.com/danwent/Perspectives-Server/issues/19) Add HTTPS support to notary servers

# Long term priorities

Long-term items are not listed in any particular priority.

* Port Perspectives to Chromium/Chrome
	* Requires functionality from Chrome first: the ability for extensions to retrieve the certificate for the current site
	* Extract browser-specific code to its own set of javascript objects (so code is organized and maintainable)
	* Set up script that converts Firefox-style localized strings to Chrome-style localized strings (should create and release a separate library for this and then use it)