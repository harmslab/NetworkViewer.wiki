# Visualizing Trajectories in the Network Viewer

<table>
<tr><td> Status </td><td> Active </td></tr>
<tr><td> Author </td><td> Sofie Christie &lt;sofie.christie@gmail.com&gt;</td></tr>
<tr><td> Created </td><td> August 3, 2015</td></tr>
<tr><td> Updated </td><td> August 3, 2015</td></tr>
<tr><td> Discussion </td><td> </td></tr>
<tr><td> Implementation </td><td> </td></tr>
</table>

## Abstract

This proposal enlists trajectories to the code, so paths that are more likely to be taken are made more obvious. This is done by thickening the lines and darkening them. By doing this, it will allow the viewer to see the paths each node is a part of.

## Purpose

In order to better understand what leads to antibiotic resistance, it is easier to visualize it. So far, the code has nodes and links, and propagating color and size. However, the viewer will need paths to see where exactly it will go. There are many trajectories, but by making the available paths obvious, the viewer will be able to see the possible paths that can be taken, which is usually much less than the number of trajectories. Therefor, the the viewer will be able to see which genes are more likely to lead to antibiotic resistance. 

## Design/implementation

As of now, the data for the nodes and links are directly put into the code, shown below.

Data-structure:

```
{
    "ref":"000",
    "directed": false,
    "graph": [],
    "nodes": [
                { 
                    "name": 0,
                    "value": 0.766,
                    "id": "010"
                },
                {
                    "name": 1,
                    "value": 0.803,
                    "id": "011"
                },           
             ],

    "links": [
                {
                    "source": 0,
                    "tsize": 0.803,
                    "ssize": 0.766,
                    "target": 1
                },
             ],
    "multigraph": false
};
```

However, the data for the trajectories should not be put directly put into the code. Instead, it is calculated by JSON, and loads it in with the same structure. It should have a `source` field to indicate it's source node, and a `target` field to indicate it's target node. The `paths` field includes the `index`, `weight`, `rank`, and the `nodes` it goes through. This will determine the thickness of the path.

JSON data-structure:

```
{
    "source": 1,
    "target": 4,
    "paths": [
                {
                    "index": 1,
                    "weight": 1,
                    "rank": 1,
                    "nodes": [1, 2, 4]
                },
                {   
                    "index": 2,
                    "weight": 0.5,
                    "rank": 2,
                    "nodes": [1, 3, 4]
                },
             ]
};
```
    

## Future work

