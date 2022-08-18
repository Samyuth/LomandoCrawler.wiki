In this repository there are a few different representations that are used for the parsed choices. Primarily the general purpose tool used is to render initial graphs is PyVis. This is the base library from which the application currently deployed at [fierce-taiga-17101.herokuapp.com/](https://fierce-taiga-17101.herokuapp.com/) is built. This library comes with a network.json file that can be output that essentially contains a list of the nodes and edges. The other representation is custom json file called a grid map representation. This is rendered by the Tsukihime crawler script.

## Network.json

This file will come in the form of the following:
```
{
    "nodes": [
        {
            "label": "A",
            "id": "j64oZLF443g"
        },
        {
            "label": "B",
            "id": "mGtFUm-sgh4"
        }
    ],
    "edges": [
        {
            "from": "j64oZLF443g",
            "to": "mGtFUm-sgh4"
        }
    ]
}
```

In the above all nodes have a label and an id which is generated. The edges have a simple from and to attribute. Other options can be added here which may be useful if using the visjs format for which this format is created. Below are an example of a node and label in the Markiplier network:

```
{
    "label": "In Space with Markiplier: Part 1",
    "id": "j64oZLF443g",
    "shape": "image",
    "image": "https://i.ytimg.com/vi_webp/j64oZLF443g/default.webp"
}
{
    "from": "j64oZLF443g",
    "to": "mGtFUm-sgh4",
    "color": "red"
}
```