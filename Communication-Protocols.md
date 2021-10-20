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
1. stores its hash in the Votes Storage
2. updates corresponding rows in Tags Storage
3. sends the Vote to its peers

The node considers that a Vote is valid if:
1. the Vote is not too old (it was generated not more then m=10 minutes ago)
2. the hash of the Vote is not already stored by the node
3. the MagnetLink has correct format.

# Lazy Synchronization Protocol

The protocol allows to synchronize tags in a lazy format: only on demand. 
Let suppose the node was requested to find such files that attributes A1,...An equal V1,...Vn. The node queries its peers for each of the attributes with the given value to provide topN (according to the number of Votes) files. As the response, for each pair (A,V) the peer returns tuple (MagnetLink, Votes, Hashes) where Hashes is the list of hashes from the Hashes storage that influence the value of Votes.
For each tuple (MagnetLink, A, V) information about which was received from at least P=4 peers, the node can update its Tags Storage by the next rule: the new value of Votes equals median of all received values. All received hashes are added to the Hashes Storage by the usual rule.

# Storages
In order to provide services described by the Protocols, several storages should be used:

## Votes Storage
In this storage the hashes of the Votes processed by the node are stored. In order to save space, only recent records are stored. More formally, as soon as $m$ minutes since the Vote generation pasts, it should be removed from the Storage.

## Tags Storage
In this storage the node collects statistics built on the basis of the users' Votes. More formally, the storage consists of rows (M, A, V, Votes), where Votes is the total number of votes given for the statement "Attribute A of the file M equals V).