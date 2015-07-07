# Rackyview Privacy Policy 

**There are no ads, no analytics, no third-party, no user tracking, no in-app purchases. Only Rackspace's services.**

The app communicates over a secure connection(https) and everything it does is documented in Rackspace's API documentation: http://docs.rackspace.com/. There's a trick to reaching ticketing though. That API is not exactly documented, but it works. It's the same method the Rackspace website uses.

Normally the app only keeps the authtoken that is returned by Rackspace's identity API in the normal appdata area. The authtoken expires in about 24hrs, or some amount of idle time. Just like how you login to the website and it eventually logs you out if you don't do anything.

If you get tired of entering your password, there is a "Save Password" option. If you use it, your password is [encrypted](https://raw.githubusercontent.com/tokunbo/rackyview/master/rackyview/rngCrypt.c) as best as I can then put into the iOS device's keychain. I'm not a cryptography expert so the encryption I do means nothing. I just did it for fun. But the fact that it's stored in the keychain protects your password with Apple's Security experts. Only the app that put the data there is the app that can get it out. It's the safest place in an iOS device to put sensitive data.

That's it.

