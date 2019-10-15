* code： https://github.com/allem40306/Codebook/blob/master/Graph/Dijkstra.cpp
* Usage
```
Usage
Dijkstra dijkstra; // declare
dijkstra.init();
dijsktra.addEdge(int from, int to, int w); // add a directional Edge
dijkstra.dijkstra(int s) // calculation shortest distance from s
```

* Example
```cpp
int main()
{
    IOS;
    Dijkstra dijkstra;
    dijkstra.init();
    vector<Edge> edges = {{0, 1, 1}, {1, 2, 7}, {0, 3, 2}, {3, 2, 4}, {0, 2, 9}};
    for(auto edge: edges)
    {
        dijkstra.addEdge(edge.from, edge.to, edge.w);
    }
    dijkstra.dijkstra(0);
    cout << dijkstra.d[2] << '\n'; 
}
```
```
6
```
* test problem：TBA