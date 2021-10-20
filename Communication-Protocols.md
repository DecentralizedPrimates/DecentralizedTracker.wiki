The communication protocols describe how nodes of the Network communicate with each other.

# File Transfer Protocol
The responsibility of file transfer fully relies on the LibTorrent implementation based on the [DHT](http://bittorrent.org/beps/bep_0005.html). The nodes will NOT use global DHT but a local one. It will allow to use DHT not only for the purposes of this protocol but also for the purposes of other protocols. Such an approach requires deploying own bootstrap nodes.

Note. Another possibility  of implementation of the Decentralized Torrent is using two DHT: a global one for File Transfer and a local one for tracker.

# Tags Distribution Protocol
The protocol provides the nodes with the possibility of distribution tags over the Network and in basic implementation assumes that all nodes store all tags.

A tag is a short description of the torrent content.

The spreading the tags is performed via [Gossip Protocol](https://en.wikipedia.org/wiki/Gossip_protocol). In order to notify the Network about new tags, the node should send to all its peers (according to the DHT) the tuple called Vote
`(MagnetLink, Time, Tags, Sault)`, where MagnetLink is in fact the corresponding content URI, Time is the time of the Vote generation, Tags is a dictionary of tags (keys - attributes, e.g. title), salt - random number. 

As soon as a node receives such a Vote it checks whether it is valid and in case of validity it
1. stores its hash in local storage
2. takes into account the tags given in the vote (adds 1 to the corresponding counter)
3. sends the Vote to its peers
The node considers that a Vote is valid if:
1. the Vote is not too old (it was generated not more then m=10 minutes ago)
2. the hash of the Vote is not already stored by the node
3. the MagnetLink has correct format.

# Lazy Synchronization Protocol

The protocol allows to synchronize tags in a lazy format: only on demand.
As soon as a search query is given to the node, it asks all its peers for information

 most relevant content for the given tag and tries to take into account the fact hat the network connection is not ideal so the Tags Distribution Protocol does not guarantee that all the nodes have the same set of tags.
In order to process a query the node locally finds the most relevant content for the tag and queries his peers for their opinion. After receiving the opinions the node averages them and chooses the necessary number of the most relevant.

Note. The protocol does not determine the definition of relevance. For the first version we consider that the more Votes are collected, the more relevant the content is.