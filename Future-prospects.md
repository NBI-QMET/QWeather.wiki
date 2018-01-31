1. Make servers able to broadcast (publish) messages, and make clients able to subscribe to these. Consider doing it through a dedicated port, to use the already implemented xpub/xsub sockets
2. Allow a high speed connection to be established between a client and a server, through a dedicated port, if time is of the essence
3. Handle multiple message calls to the same server