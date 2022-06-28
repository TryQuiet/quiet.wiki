### Is Quiet “federated”? Do I need to set up a server?

No! We don't believe in forcing users to choose between running their own server and trusting someone else's, so we made Quiet fully peer-to-peer.

### Does Quiet use servers at all?

Quiet uses the Tor network, specifically its guard nodes and relay nodes. (Those are servers in a sense, though not in the typical sense.) Quiet also uses Github to deliver updated versions of Quiet. Other than that, Quiet is fully peer-to-peer.

### Does Quiet ever use IP addresses to connect to peers?

No, only Tor onion addresses.

### What protocol do peers connect with?

Members of a Quiet community (analogous to a Slack organization or a Discord "server") use libp2p/IPFS to connect to each other, over Tor, in an insular network for a specific community.

### Does Quiet ever connect to a global IPFS network?

No. Each community creates its own totally isolated IPFS network, with members connecting over Tor.

### Why does Quiet use Tor? Do you really need anonymity and censorship resistance?

If not done carefully, decentralized tools can quickly become *less private* than centralized alternatives. Tor is essential to achieving a baseline level of privacy in Quiet because it gives us clear guarantees that make reasoning about the privacy properties of the overall system much easier. 

IP addresses can reveal a lot of information. They could reveal where you live, where you are now, and your approximate movements throughout the day, as well as your institutional affiliation if you are connecting via an academic or company network. In a centralized messaging app, everyone connects through a central server, so this information is only revealed to the server, which can use it responsibly. They might reveal it to advertisers or government, but not to random users. However, in a peer-to-peer network, an IP address could easily be revealed to many or all random users.

A user of a messaging app would not expect to reveal their approximate location, educator, and/or employer to other random users. Nor would they expect to be sued by a copyright troll over an image *posted by someone else.* But a decentralized messaging app that exposes user IP addresses could do both of these things.

Without something like Tor (or a VPN) a decentralized messaging app would be *less private* and *worse* than its centralized competitor, leaking this sensitive IP address information. As everyone who has ever received a warning letter for using Bittorrent knows, this can be quite an unpleasant surprise. Decentralized apps need Tor (or something like it) not for "dark web" style anonymity—they need it to just maintain parity with the built-in privacy of centralized apps like Slack and Discord.

Tor also makes [NAT traversal](https://en.wikipedia.org/wiki/NAT_traversal) and peer discovery much simpler and more reliable, because Tor onion addresses travel with users as they move between networks, and because anyone connected to the Tor network can receive incoming connections to their onion address. Typically, peer discovery and NAT traversal approaches in peer-to-peer networks leak metadata to centralized services. Tor lets Quiet avoid this.

### If the Tor network goes down, will Quiet still work?

No. For now, Quiet depends on Tor. However Tor is very reliable, and Quiet is fairly robust to degradation in the Tor network. See: status.torproject.org

### Isn't Tor slow? Are messages slow to arrive?

We're still collecting data on Quiet's scaling properties, but messaging works well for us, and typically when we see something is a little slow it is not Tor's fault. 

### Does Quiet have direct messages?

Not yet, but it will. Users will be able to send private direct messages to other users in their community. Messages will be shared to all users in the community, but they will be encrypted to the recipient’s public key. This increases message availability and lets users send messages to others who are currently offline, at the cost of leaking some metadata to other community members. In the future, we can avoid metadata leaks—at some cost to message availability—by putting DM conversations in their own "community".

### Does Quiet use a blockchain?

No. Quiet uses a [CRDT](https://en.wikipedia.org/wiki/Conflict-free_replicated_data_type) called [OrbitDB](https://orbitdb.org/). CRDTs and blockchains both exist to reach consensus between nodes in a distributed system. But a CRDT doesn’t require money, proof-of-work, or proof-of-stake, and in return for these advantages a CRDT cannot do everything a blockchain can. Specifically, a CRDT cannot decide definitively who did what *first*. This matters a lot for applications like registering a domain name or sending money, but it does not matter as much for messaging. A CRDT can achieve consensus for data whose order doesn’t strictly matter.

### So a CRDT can’t handle ordering? Then how do you use it to make a messaging app?

While a CRDT can’t put changes in a single, strict order. it can still put changes in a branching, relative order, like a threaded conversation on reddit. Users can prove that a reply was sent after the message it’s a reply to, so the app can provide some guarantees about the order of messages. And it can ensure that all users eventually see the same ordering of messages—which avoids one category of misunderstanding—just not that this ordering is correct. There are also things we can do separately from a CRDT, based on the user’s subjective view of the network or on trusting other users, to improve messaging ordering. 

### How does Quiet order messages right now?

Right now, in the simplest, least-secure way possible. Each message includes a timestamp and Quiet trusts that these timestamps are correct. We plan to make this stricter in a number of ways.

### Can messages be deleted?

Not yet, but in future versions of Quiet users will be able to delete messages and set global retention limits (disappearing messages). This is a tricky feature to implement in a distributed system but we believe deletion is essential to protecting user privacy. 

### Does Quiet work on mobile? 

Not yet, but it will. We have built a proof-of-concept React Native app for Android and iOS and plan to launch mobile apps this year.

### Don’t iOS push notifications require a central server?

For now, unfortunately, yes. We will provide push notifications on iOS for users who want to enable it. But Android users will probably not need to use a push notification server. 