This page is to track major features that have been suggested for future development: 

* Chrome support:  A very common request.  Currently, google chrome does not support the APIs we would need to implement Perspectives as we do in Firefox.  We are currently working on a proof-of-concept for chrome.  If you have experience with Chrome development, please contact us.  

* Ability to override certificate errors for sites referenced in embedded content (e.g., when a page for www.google.com references images.google.com).  See issue filed [[here | https://github.com/danwent/Perspectives/issues#issue/14 ]]

* Consider caching more on the client side, or even pre-emptively pushing data to the clients.  This would have privacy benefits for clients, prevent adversaries from dropping requests, get faster lookups, survive notary failures, etc.  