### Accessing TGView3D
There are two ways of starting TGView3D:

1. With a browser: https://tgview3d.mathhub.info
2. With the desktop application, see [releases](https://github.com/UniFormal/TGView3D/releases)

### Loading Graphs
To access graphs, you can browse [MathHub](https://mathhub.info/library) or load it directly with TGView3D.
You can:
1. Extend the URL with a link to a JSON graph file like this: https://tgview3d.mathhub.info/?https://kwarc.info/teaching/IWGS/graph.json
2. Enter an absolute URL into the UI field or select localhost to get localhost:8080 or mathhub for https://mmt.mathhub.info/ as prefix.
3. Select a local JSON file.
4. Choose an example graph from the example list.

![](TGView3D/Gallery/select.gif)

### Working with Graphs

#### Customization
- Hide edge types by deselecting the box left to the node types
- Change the [layout handling](https://github.com/UniFormal/TGView3D/wiki/Layouting) of edge types by selecting another option below the respective node type.

#### Exploration
- Hide distant edges to focus on nearer parts of the graph: Deselect 'Show Full Graph'
- Crawl through the graph by selecting nodes and their direct neighbors: Deselect 'Show All Edges'
- Show successor/predecessor subgraph of node: Select node and click on 'Node Bicone' Button (clicking on the button with same node selection again disables the bicone)
- Change node spacing with the 'Scale Graph' Slider in the UI








