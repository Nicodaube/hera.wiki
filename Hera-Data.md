# :information_source: Usage

hera_data is used to store all the data gathered throughout your GRiSP application. It uses the `gen_server` behavior to encapsulate the storing and fetching of data in a map and make them available to the upper level application.

# :hammer: API
## hera_data:store(Name, Node, Seq, Values)

This function is used to store data in the map. The arguments are:
* `Name` is the name of the value being stored (usually an atom (ex: angle)).
* `Node` is the origin of this value.
* `Seq` is the sequence number for this value.
* `Values` is the actual set of values being stored in the map.

## hera_data:get(Name) or hera_data:get(Name, Node)

This function is used to fetch data from the map, it can be used in two forms : 
* `hera_data:get(Name)` : get the value with the highest sequence number corresponding to name. :warning: if several nodes stored the same data under the same name, you will receive a list of values.
* `hera_data:get(Name, Node)` : get the value with the highest sequence number corresponding to the name and stored by the specified node.

:warning: The return format is a bit peculiar, it is of the form `[{Node, Seq, Timestamp, Values}]` or `[]` if the data does not exist :warning: 

| [:arrow_backward: Previous Page](https://github.com/Nicodaube/hera/wiki/Hera-Measure) | [:house:](https://github.com/Nicodaube/hera/wiki/Home) | [:arrow_forward: Next Page](https://github.com/Nicodaube/hera/wiki/Hera-Com)
| --- | --- | ---