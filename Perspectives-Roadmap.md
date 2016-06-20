This page outlines the plans for Perspectives features that are relevant and visible to users, both short-term and long-term. It will be updated whenever features are completed or plans change (see the top of the page to note the time of last update).

Features and fixes are tracked using GitHub Issues. This page is meant to simply collect and group the overall state of current issues to show our current priorities.

Questions, comments, and suggestions about the Perspectives Roadmap should be [sent to the mailing list](https:/groups.google.com/group/perspectives-dev).

# Current short-term priorities

1. [Client #143](/danwent/Perspectives/issues/143) Fix getRecentBadCerts behaviour -- lambdor
1. [Client #132](/danwent/Perspectives/issues/132) Add distrust all Authorities button -- lambdor
    1. [additional features](/lambdor/Perspectives/commit/8b409b96d2a4508453cecacd9335eb4be692107b)
1. [AMO Blocking Issues](/danwent/Perspectives/labels/blocks_amo_approval) Several issues are preventing Perspectives v4.6 from being fully approved by the addons.mozilla.org editing group. This affects how Perspectives is displayed on the amo website. -- daveschaefer
  * The fix for this has been released as version 4.6.4, and uploaded to AMO for review! We will release a new version as soon as this is done.
1. [Server #46](/danwent/Perspectives-Server/issues/46) Make default notaries more responsive/set up nginx proxies on default notaries -- daveschaefer
1. [Server #45](/danwent/Perspectives-Server/issues/45) Scanner refactoring. Multipe issues that need fixing. -- daveschaefer
    1. This would be much easier and faster if we refactored the scanner component so it was easier to test
1. [Server #30](/danwent/Perspectives-Server/issues/30) Extract certificate data to separate database table. This is required to keep our database sizes sane, especially if we will be storing more than one type of certificate fingerprint -- daveschaefer
1. [Server #22](/danwent/Perspectives-Server/issues/22) Fix server to display use SHA256 hashes -- daveschaefer
    1. Add a database field to store SHA256 hashes
    1. Have the scanner begin calculating and both storing both hashes
    1. Set a new way to request the SHA256 hash type when asking a server for info
1. Upgrade existing servers to use the new hash code. Let them begin gathering data. -- daveschaefer
    1. Upgrading the heroku notaries will be easier. Upgrading the aws notaries will be more difficult, and they will have to go through two schema upgrades (2.x -> 3.0, and 3.0 -> newest).
1. [Client #149](/danwent/Perspectives/issues/149) Client support for SHA256 hashes. -- lambdor

# Medium-term

Medium-term items are not listed in any particular priority.

* [Client #60](danwent/Perspectives/issues/60), [Client #85](danwent/Perspectives/issues/85), [Client #103](danwent/Perspectives/issues/103) - Merge [tabinfo restructuring into master branch](lambdor/Perspectives/tree/tabinfo_restructuring) -- lambdor
    1. actual merge
    1. cleanup formatting and style(!) from 4.6 after merge with tabinfo_restructuring
* [Server #19](/danwent/Perspectives-Server/issues/19) Add HTTPS support to notary servers -- daveschaefer
* [Client #81](/danwent/Perspectives/issues/81) Query notaries over HTTPS
* [Client #14](/danwent/Perspectives/issues/14) also validate certificates for embedded content that goes to a different domain -- lambdor

# Long term priorities

Long-term items are not listed in any particular priority.

* Port Perspectives to Chromium/Chrome
    1. Extract browser-specific code to its own set of javascript objects (so code is organized and maintainable). This will probably be a by-product of the tabinfo_restrcturing merge.
    1. Requires functionality from Chrome first: the ability for extensions to retrieve the certificate for the current site
    1. Set up script that converts Firefox-style localized strings to Chrome-style localized strings (should create and release a separate library for this and then use it)
* [Client #126](danwent/Perspectives/issues/126) Real-time view for notary results
* [Client #76](danwent/Perspectives/issues/76) Restartless extension