# Problem Description

## Task 

* Compute the distance between several pairs of nodes in the network.

## Input Format 

* The first line contains two integers 𝑛 and 𝑚 — the number of nodes and edges in the network, respectively. 
* The nodes are numbered from 1 to 𝑛. 
* Each of the following 𝑚 lines contains three integers 𝑢, 𝑣 and 𝑙 describing a directed edge (𝑢, 𝑣) of length 𝑙 from the node number 𝑢 to the node number 𝑣. 
* Note that some social networks are represented by directed graphs while some other correspond naturally to undirected graphs. 
* For example, Twitter is a directed graph (with a directed edge (𝑢, 𝑣) meaning that 𝑢 follows 𝑣). 
* While Facebook is an undirected graph (where an undirected edge {𝑢, 𝑣} means that 𝑢 and 𝑣 are friends). 
* In this problem, we work with directed graphs only for a simple reason. 
* It is easy to turn an undirected graph into a directed one: just replace each undirected edge {𝑢, 𝑣} with a pair of directed edges (𝑢, 𝑣) and (𝑣, 𝑢). 
* The next line contains an integer 𝑞 — the number of queries for computing the distance. 
* Each of the following 𝑞 lines contains two integers 𝑢 and 𝑣 — the numbers of the two nodes to compute the distance from 𝑢 to 𝑣.

## Constraints 

```markdown

1 ≤ 𝑛 ≤ 1 000 000; 
1 ≤ 𝑚 ≤ 6 000 000; 
1 ≤ 𝑢, 𝑣 ≤ 𝑛; 
1 ≤ 𝑙 ≤ 1 000; 
1 ≤ 𝑞 ≤ 1 000.

```

* For Python2, Python3, Ruby and JavaScript, 1 ≤ 𝑚 ≤ 2 000 000.

## Output Format 

* For each query, output one integer on a separate line. 
* If there is no path from 𝑢 to 𝑣, output −1. 
* Otherwise, output the distance from 𝑢 to 𝑣.

### Time Limit

| Language   | C | C++ | Java | Python | C# | Haskell | JavaScript | Ruby | Scala |
|------------|---|-----|------|--------|----|---------|------------|------|-------|
| Time (Sec) | 25 | 25   | 125    | 150     | 37.5  | 50       | 150         | 150   | 150     |


### Memory Limit

* 2048 MB

### Sample 1

**Input**

```markdown

2 1
1 2 1
4
1 1
2 2
1 2
2 1

```

**Output**

```markdown

0
0
1
-1

```

**Explanation**

```mermaid
---
config:
  theme: redux
  layout: fixed
  themeVariables:
    primaryColor: '#FFFFFF'
    primaryTextColor: '#334155'
    lineColor: '#94A3B8'
    edgeLabelColor: '#FF0000'
    edgeLabelBackground: '#26272B'
    textColor: '#F59E0B'
---
flowchart TB
    n1(("1")) L_n1_n3_0@-- 1 --> n3(("2"))

    linkStyle 0 stroke:#AA00FF,fill:none

    L_n1_n3_0@{ animation: slow }

    classDef vertex fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px
    class n1,n2,n3,n4,n5 vertex
```

```markdown

 ------                         ------  
|       |           1          |       |
|   1   +--------------------->|   2   |
|       |                      |       |
 ------                         ------  

```

* The distance from a node to itself is always 0. 
* The distance from 1 to 2 is 1, and there is no path from 2 to 1.

### Sample 2

**Input**

```markdown

4 4
1 2 1
4 1 2
2 3 2
1 3 5
1
1 3

```

**Output**

```markdown

3

```

**Explanation**

```mermaid
---
config:
  theme: redux
  layout: fixed
  themeVariables:
    primaryColor: '#FFFFFF'
    primaryTextColor: '#334155'
    lineColor: '#94A3B8'
    edgeLabelColor: '#FF0000'
    edgeLabelBackground: '#26272B'
    textColor: '#F59E0B'
---
flowchart TB
    n1(("2")) L_n1_n3_0@-- 2 --> n3(("3"))
    n4(("1")) L_n4_n3_2@-- 5 --> n3
    n4 L_n4_n1_1@-- 1 --> n1
    n5(("4")) L_n5_n4_0@-- 2 --> n4

    linkStyle 0 stroke:#AA00FF,fill:none
    linkStyle 1 stroke:#AA00FF,fill:none
    linkStyle 2 stroke:#AA00FF,fill:none
    linkStyle 3 stroke:#AA00FF,fill:none

    L_n1_n3_0@{ animation: slow }
    L_n4_n3_2@{ animation: slow } 
    L_n5_n4_0@{ animation: slow }
    L_n4_n1_1@{ animation: slow }

    classDef vertex fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px
    class n1,n2,n3,n4,n5 vertex

```

* There is a direct edge from node 1 to node 3 of length 5, but there is a shorter path 1 → 2 → 3 of length 1 + 2 = 3.

## Prerequisites

* [010bidirectionalDijkstra.md](../010lectures/010bidirectionalDijkstra.md)
* 

## Thought Process

|           Problem statement          |       Graph terminology       |
|:------------------------------------:|:-----------------------------:|
| Person                               | Vertex (node)                 |
| Relationship / connection            | Edge                          |
| Cost / length of a connection        | Edge weight                   |
| Network                              | Weighted directed graph       |
| Distance between two people          | Shortest-path distance        |
| Question asking distance from u to v | Shortest-path query           |
| No possible connection               | Unreachable vertex; output -1 |

* The given graph is a directed graph.

|        Constraint        |      Value      |            What it tells us            |
|:------------------------:|:---------------:|:--------------------------------------:|
| Number of vertices \(n\) | Up to 1,000,000 | Very large graph                       |
| Number of edges \(m\)    | Up to 6,000,000 | Very large graph                       |
| Edge weight \(l\)        | 1 to 1,000      | Strictly positive weights              |
| Number of queries \(q\)  | Up to 1,000     | Multiple shortest-path questions       |
| Memory                   | 2,048 MB        | We need memory-conscious graph storage |

* Multiple queries.
* Not a fixed source and a fixed target.
* We can get different sources and targets.

> [!Tip]
> Bidirectional Dijkstra

* How do we perform the backward search?
* Our graph is a directed graph.
* So, we reverse the graph.

| Variable |                    Meaning                   |
|:--------:|:--------------------------------------------:|
| distF[v] | Best known distance from S to v              |
| distB[v] | Best known distance from v to T              |
| pqF      | Forward priority queue                       |
| pqB      | Backward priority queue                      |
| mu       | Best complete S-to-T route discovered so far |


* A complete path means: 
  * If there is an edge, u - v, then: `d(S, u)`, `w(u, v)`, and `d(v, T)`.
* Maintain the reference: Shortest complete path found so far: `mu`
* `mu = minOf(mu, currentCompletePath)`
* The stop condition: $pqF(min) + pqB(min) &ge; mu$ 

> [!Caution]
> The graph size is enormous! How do we store it?

* We used to store a simple graph as:

```kotlin

Array(totalVertices) { mutableListOf<Edge>() }

```

* Where each vertex can store multiple edges.
* But when we have millions of edge objects, we need to think different.

> [!Tip]
> We will use **forward-star adjacency lists**, implemented **with primitive arrays**.

* Instead of storing all the edges of a vertex, and having a list of all the vertices in this way, we separate things.
* Each edge holds the reference of the next edge.
* And we have two graphs: Original and reversed.
* So, it will be like:

```markdown

headF[u] -> edge 0 -> edge 3 -> edge 5
headF[v] -> edge 1 -> edge 4

```

* And:

```markdown

headR[u] -> original incoming edges
headR[v] -> original incoming edges

```

* Breakdown:

|  Array  |                        Purpose                        |
|:-------:|:-----------------------------------------------------:|
|  headF  |    Index of the first outgoing edge of each vertex    |
|   toF   |           Destination of each original edge           |
| weightF |             Weight of each original edge              |
|  nextF  | Index of the next edge in the outgoing adjacency list |
|  headR  |    Index of the first reversed edge of each vertex    |
|   toR   |           Destination in the reversed graph           |
| weightR |             Weight of each reversed edge              |
|  nextR  | Index of the next edge in the reversed adjacency list |


* ![Adjacency Lists vs Forward-Star Graph Storage-1 - 01.webp](../../../../../../assets/images/03graph/courses/uc/module06advancedShortestPathProject/part04Assignment/01socialNetworkDistance/010Adjacency%20Lists%20vs%20Forward-Star%20Graph%20Storage-1%20-%2001.webp)

* ![Parallel Arrays vs. Adjacency Lists Infographic-2.webp](../../../../../../assets/images/03graph/courses/uc/module06advancedShortestPathProject/part04Assignment/01socialNetworkDistance/020Parallel%20Arrays%20vs.%20Adjacency%20Lists%20Infographic-2.webp)

