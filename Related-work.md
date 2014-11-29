**If you know additional projects or have more information please feel free to add them!**

# Similar approaches

## [Convergence Extra](https://github.com/mk-fg/convergence)

Convergence Extra ([AMO](https://addons.mozilla.org/en-US/firefox/addon/convergence-extra/?src=search)) is the most active fork of Convergence. The original [Convergence](https://convergence.io) ([Wikipedia](https://en.wikipedia.org/wiki/Convergence_%28SSL%29), [Github](https://github.com/moxie0/Convergence)) was a project with the focus on "Trust agility" and was actually based on the idea of Perspectives but tried to resolve some of Perspectives' limitations:

1.  No embedded content support
2.  Privacy issues
3.  Unresponsive servers

( **TODO** current status on these limitations)

* [SSL And The Future Of Authenticity (Video)](https://www.youtube.com/watch?v=pDmj_xe7EIQ)

The original project was abandoned in March 2012 ( *for reasons yet to investigate* ).

[@lambdor](https://groups.google.com/d/msg/perspectives-dev/fLPNSLGAUMc/odsqp1LR7bsJ):
> I found a list of public notaries here [Convergence Wiki - Notaries](https://github.com/moxie0/Convergence/wiki/Notaries). Of those notaries I was only able to download: thoughtcrime.org, ccsl.carleton.ca, void.gr, wsg.no, dc585.info, hsbp.org, intrepidusgroup.com, khjk.org, netomatic.de, schuurman.com, secyoure.com. Of those, using the scheme descripted in [Convergence Wiki - Notary-Protocol](https://github.com/moxie0/Convergence/wiki/Notary-Protocol), I only got reponses from:
> intrepidusgroup.com .. error 500
> secyoure.com .. error 503
> hsbp.org .. 200
>
> Try: https://notary.hsbp.org:8443/target/github.com+443
>
> Debugging the extension also revealed that Convergence suffers from the same getRecentBadCerts removal. Using the hsbp.org notary and Firefox 32 thus then successfully validated my connection. I am missing the result view of Perspectives though. So much for the current state of the network and extension of Convergence.

**TODO**

1.  Why was the original project abandoned? Did the original author come up with a problem in the underlying concept?
2.  What is the Convergence's people opinion on the current status of the project and the network?
3.  Are Convergence notaries only intended for private use?

[@mk-fg](https://github.com/mk-fg/convergence):
> ... all notaries I use are private anyway and there aren't any useable public ones (due to compatibility things outlined above), ...

## [Monkeysphere](https://web.monkeysphere.info)

Monkeysphere is a set of tools (including a Firefox extension, see [AMO](https://addons.mozilla.org/en-US/firefox/addon/monkeysphere/?src=search)) which builds on top of OpenPGP's [Web of Trust](https://en.wikipedia.org/wiki/Web_of_trust) to authenticate connections.

* [Monkeysphere: Fixing Authentication on the Net (Video)](http://www.youtube.com/watch?v=i535XVqjJco)
> 44:20 The kinds of trust that I'm talking about here and the kinds of trust that are relevant for the Web of Trust are ...
> 44:41 ... the trust in particular that **I trust this person to properly identify other parties** ...

*  [Mailinglist - Monkeysphere 0.7 compatibility with Firefox 24.](https://lists.riseup.net/www/arc/monkeysphere/2013-09/msg00003.html)
> tested successfully with [Firefox] 17.0 and 24.0
*  [Bug 769441 - Does not work with Iceweasel 33](https://lists.riseup.net/www/arc/monkeysphere/2013-09/msg00003.html)

[@lambdor](https://groups.google.com/d/msg/perspectives-dev/fLPNSLGAUMc/odsqp1LR7bsJ):
> However I couldn't even get it to show up in the browser. In the talk from Next Hope 2010 the authors mention it should show up in the status bar. The status bar was replaced by the addon bar in Firefox 4, which in turn was entirely removed in Firefox 29 >_<. I tried the "add addon bar extension" with Firefox 35, I tried the original addon bar in Firefox 28, I tried Firefox 22 which is the last officially supported version. I also tried Firefox 3.6 but they didn't support Linux x64 back then so I gave up. Besides that, the actual extension code is very minimalistic and there is nothing to loot, except perhaps for the overall approach, which is very interesting.

**TODO**

1.  Contact the Monkeysphere authors on the current state of the Firefox extension!
2.  How do you get the Firefox extension to work?
3.  **Do they Monkeysphere people consider "network perspective" (i.e. notaries) obsolete or do they see a place on top of the Monkeysphere layer? (IMPORTANT!)**

## [FreeSpeechMe](https://www.freespeechme.org)

FreeSpeechMe is a fork of Convergence ([Github](https://github.com/namecoin/Convergence)) which uses the [Namecoin](https://en.wikipedia.org/wiki/Namecoin) blockchain to authenticate(?) connections.

## [Certificate Patrol](https://patrol.psyced.org)

[AMO](https://addons.mozilla.org/en-US/firefox/addon/certificate-patrol/?src=ss)

# Different approaches

## [Sovereign Keys](https://www.eff.org/sovereign-keys)

[Sovereign Keys: A Proposal to Make HTTPS and Email More Secure](https://www.eff.org/deeplinks/2011/11/sovereign-keys-proposal-make-https-and-email-more-secure)

## Trust on first use (TOFU)

The TOFU principle assumes that an attack is unlikely to happen on the first connection to a host. The certificate is cached and later used in any subsequent connections. While it works most of the time it is inherently insecure and also doesn't accommodate for new or additional certificates of the same host.

## [Trust Assertions for Certificate Keys (TACK)](http://tack.io)

trust on first use

[Digital Underground - Moxie Marlinspike on TACK, Convergence and Trust Agility](http://threatpost.com/moxie-marlinspike-tack-convergence-and-trust-agility-053012/76622)

## [Secure Links](http://www.secure-links.org)

Example:
`<a link-security="expiry=1357849989;
pin-sha256=YWRmYXNkZmFzZGZhc2RmcXdlcnF3ZXJxd2VycXdlcnF=;
pin-sha256=LPJNul+wow4m6DsqxbninhsWHlwfp0JecwQzYpOLmCQ=;"
href="https://www.example.com">a secure link!</a>`

> Some of these directives relate to protocols (DNSSEC, DANE, CT, TACK, Sovereign Keys) which aren't yet widely deployed, but they demonstrate the power of the s-link framework.

## [Certificate Transparency](http://www.certificate-transparency.org)

Certificate transparency enables anyone to run a server with an "append-only" log of certificates (and expirations, revocations etc.) and provide an oversight of all CA certificates on the web. Because any new entry is hashed with the hash of the previous entry the log cannot be altered and rogue CAs or maliciously issued certificates can be more easily revealed (see DigiNotar incident).

## [Accountable Key Infrastructure (AKI)]()

[Accountable Key Infrastructure (AKI): A Proposal for a Public-Key Validation Infrastructure (PDF)](https://www.cs.cmu.edu/~xia/resources/Documents/kim-www13.pdf)

## [Public Key Pinning](https://tools.ietf.org/wg/websec/draft-ietf-websec-key-pinning)

# Certificate extensions

## [DNSSEC](https://www.dnssec-deployment.org)

[Wikipedia](https://en.wikipedia.org/wiki/Domain_Name_System_Security_Extensions)

## [DANE](http://datatracker.ietf.org/wg/dane)

[Wikipedia](https://en.wikipedia.org/wiki/DNS-based_Authentication_of_Named_Entities)

## [Online Certificate Status Protocol (OCSP) stapling](https://en.wikipedia.org/wiki/OCSP_stapling)

X.509 certificates provide two revocation mechanisms:

1. [Certificate Revokation Lists (CRL)](https://en.wikipedia.org/wiki/Revocation_list) which are lists of all revoked certificates by a CA. Because the list grew too large over time they are no longer used.
2. [OCSP](https://en.wikipedia.org/wiki/Online_Certificate_Status_Protocol) which enables querying the current status of a single certificate. Because this reveals the visited site to the CA it raises a privacy issue.

OCSP stapling "staples" the OCSP status of the certificate to the response of the visited webserver. The integrity of the response is guaranteed by the signature of the CA.

# Alternative networks

## [Tor](https://www.torproject.org)

[Wikipedia](https://www.torproject.org)

## [Freenet](https://freenetproject.org)

[Wikipedia](https://en.wikipedia.org/wiki/Freenet)

## [Invisible Internet Project (I2P)](https://geti2p.net)

[Wikipedia](https://en.wikipedia.org/wiki/I2P)

# Comparisons

* OWASP AppSec Research 2013 - A Qualitative Comparison of SSL
  Validation Alternatives ([PDF](https://www.owasp.org/images/d/d4/A_Qualitative_Comparison_of_SSL_Validation_Alternatives_-_Henning_Perl%2BMichael_Brenner%2BMathew_Smith.pdf), [Video](https://www.youtube.com/watch?v=4bEGomcR6QU)): ![a qualitative comparison of ssl validation alternatives comparison](https://cloud.githubusercontent.com/assets/275915/5173732/5477cba6-742b-11e4-965e-13607f4f5b66.png)

* [Accountable Key Infrastructure (AKI): A Proposal for a Public-Key Validation Infrastructure (PDF)](https://www.cs.cmu.edu/~xia/resources/Documents/kim-www13.pdf): ![accountable key infrastructure comparison](https://cloud.githubusercontent.com/assets/275915/5173726/4610277a-742b-11e4-89d4-1e3ec36cb66a.png)
  *  SLC .. Short-Lived Certificates
  *  SK .. Sovereign Keys
  *  CT .. Certificate Transparency

* [Certificate Transparency - Comparison with Other Technologies](http://www.certificate-transparency.org/comparison)