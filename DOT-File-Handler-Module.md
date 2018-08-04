![](DOT%20File%20Handler%20Module.png)

## Writer
The dot file writing system writes out the name of the file in the format:
<br>`digraph "NAME" {`<br>

All of the nodes are then written out as follows:
<br>`NODE_NAME [weight=W, startTime=S, processor=P];`

Then the links are written out:
<br>`NODE_A -> NODE_B [weight=W];`

## Reader
The reader converts the file into an input stream, which is then split into tokens. A token is defined to be a single unit of interpretation. This can be a single symbol like a `+`, or a word such as `digraph` or `34`. Comments are also considered a single token. HTML strings are not supported.

These tokens are then read into a graph as governed by the format documented [here](https://www.graphviz.org/doc/info/lang.html) clusters and sub-graphs are also not supported.