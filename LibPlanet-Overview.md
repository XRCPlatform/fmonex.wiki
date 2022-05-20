Libplanet is a network/storage library for games that run in distributed P2P network. In many traditional multiplayer games, it was up to the game server to manage the network and the state of games.

![LibPlanet-1](uploads/e47d498e1975dd3a218fee53027cf56d/LibPlanet-1.png)

But with Libplanet, all game clients can manage their own game state, enabling multiplayer games to be implemented without a central server.

![LibPlanet-2](uploads/13447ed3bfaba2adad4cdfc7d8e6bfdf/LibPlanet-2.png)

**Action and State**

As mentioned above, games using Libplanet can manage their state from each client, not from a central server. The State of games is transitioned through an Action.

![LibPlanet-3](uploads/04fde437047263cd38e2c6b95c74331a/LibPlanet-3.png)

- Because the way of transitioning the State through an Action depends on each game, Libplanet does not directly provide implementation of the Action and only provides the interface IAction.
- The State is expressed in key-value pairs, and you can set appropriate values for each game.
- The State is readable at any point, but transitioning it is only possible through an Action.
- Libplanet does not directly share the transitioned State, but only shares the Action that will transition the State. Also, because State transitioned by an Action occurs on all nodes in the network, the Action must be written deterministically to return the same result from all nodes.

**Transaction and Block**

In order to share an Action, Libplanet uses 2 concepts internally: Block and Transaction.

![LibPlanet-4](uploads/eb1c224e272341d9b0ea2e5dc57c8390/LibPlanet-4.png)

Transaction is a bundle of Actions and has the following characteristics:

- Transaction is signed using a private key of the creator(signer) of Transaction and Action.
- Transaction may not include an Action.
- Action in Transaction can be specified in the order of execution and ensures same order execution on all nodes.
- Transaction does not include the game code and cannot be extended. All game logic is implemented through Action.
- It is the game developer's freedom to decide how to group Action units. See this document for more information.

Block is a bundle of Transaction and has the following characteristics:

- Block is the smallest unit of mutual Actions in the network. Actions in a Block are either all evaluated, or all not evaluated.
- A Block may include many Transactions or may not include any Transaction.
- A Block may contain multiple users' Transactions.
- A Block does not include game code and cannot be extended by the game developer.
- Block's Transactions are evaluated in the order of execution calculated by deterministic random number to transition the state.

**BlockChain**

To manage these Blocks, Libplanet offers a class called BlockChain<T>. This class allows game developers to:

- Create and register Transactions that contain desired Actions.
- Mine Blocks with registered Transactions.
- Inquire State obtained by evaluating Blocks.


