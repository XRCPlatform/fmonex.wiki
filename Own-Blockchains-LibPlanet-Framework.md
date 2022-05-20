FM.ONE is using two blockchains which are based on LibPlanet framework.

Libplanet has the feature to store Blocks and Transactions, as well as sharing them across other nodes in the P2P network. Game developers can use the @"Libplanet.Net.Swarm`1" class to propagate or receive Blocks from other nodes in the network.

Also, because the network is a P2P network without a central server, @"Libplanet.Net.Swarm`1" also does not need a specific server, however, it is necessary to specify a seed node with a specific address to configure the network. These seed nodes are completely the same as other nodes, except that they must have an IP address or domain accessible from the Internet.

- [LibPlanet Overview](LibPlanet-Overview)
- [LibPlanet Design](LibPlanet-Design)
- https://docs.libplanet.io

**FM.ONE changes in LibPlanet Framework**

For FM.ONE needs was necessary to change solution of LibPlanet is several cases:

1. Mining - LibPlanet is using POW but FM.ONE LibPlanet Proof-Of-Time.
2. LibPlanet is missing a lot of events call after some activity is done/or in progress.
3. FM.ONE LibPlanet is using another NetMQ Library because of Tor Project needs.
4. FM.ONE LibPlanet is using a Tor Project. It isnt exactly Peer-2-Peer.

**Mining**

FM.ONE using "Proof-Of-Time" mining method. It means that mining doesn't needs too much computing power and electricity. 

Benefits:
- anyone connected to network is miner
- you need any computer where is possible to run Windows or Linux (or in future MacOSX)
- **time is everywhere. Has unlimited power and we can't stop it - unstoppable mining power**
- new block is created in case of some new action in mempool only (there arent blocks with zero content)
- electricity free solution
