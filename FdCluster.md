Welcome to the fdcluster wiki!

[Data]
## QSO flow
When a new QSO is entered at a node, A [JSON](https://www.json.org/json-en.html) representation is created and:
* Appended to the local journal file.
* Broadcast to all active nodes via IP Multicast.
