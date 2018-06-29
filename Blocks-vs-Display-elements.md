In figuring out how to display the data, and how to format the data to best display it, the distinction between a block and a display element came up.

Blocks are both a client and server side construct, and are detailed in their own article.

On the other hand, display elements are a mere client-side thing. They are an Object composed of the following four attributes:

* `startpct`
* `endpct`
* `color` (optional, defaults to "white")
* `linkedblocks`

The first three attributes are pretty self explanatory.

The last one stores the block(s) that are assigned to it. This is always a list.

For example, if a display element is assigned to a block `B`, `linkedblocks` would take the value `[B]`.

If it were to be assigned to two blocks `B`and `C` at the same time, through overlaying, it would now take the value `[B, C]`.