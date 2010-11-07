What is new in Perspectives 4.0 Release?  (11/6/10) 

We've made improvements in response to some of the most frequent requests from users, including:  

* Ability to report a suspicious certificate to the Perspectives team.  Over time we hope to use this data to improve Perspectives and gain insights into the frequency and type of such attacks.  
* Cleaned up Javascript code to use its own namespace.  This avoids conflicts with other extensions and was required for getting the extension hosted as a "public" extension on addons.mozilla.org . 
* Default extension update now happens from addons.mozilla.org .  
* New algorithm for trusting certificates from sites that regularly use multiple different SSL certificates.   This is common for some large banking sites. 
* Ability for user to whitelist sites/domains, causing perspectives to always override security errors for those sites.  This is particularly useful if a site is known not to work well with Perspectives (e.g., it is on an internal LAN not reachable by Perspectives notary servers). 
* Support for beta releases of Firefox 4.0. 
* Removed DNS look-ups that "leaked" info when the user was using an anonomysing proxy like TOR.
* Better handling of pages with mixed content.  No longer show a green check-mark if the page include insecure content.  
* Ability to explicitly request a notary query for the current page, even if Perspectives would not query by default.  
* Many other fixes/enhancements

We expect to release a bug-fix release (4.1) update in another week or two that will address issues introduced by this release, so get those bug reports in ASAP.  Thanks,

The Perspectives Team

