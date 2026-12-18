# BFS-and-DFS
"""
BFS and DFS on a graph stored as an adjacency list.

BFS: visits nodes level by level, using a QUEUE (first in, first out).
DFS: goes as deep as possible first, using RECURSION (the call stack).
Both run in O(V + E) time, where V = nodes and E = edges.
"""

from collections import deque


def bfs(graph, start):
    visited = {start}        # nodes already discovered
    queue = deque([start])   # nodes waiting to be processed
    order = []               # order in which nodes are visited

    while queue:
        node = queue.popleft()            # take from the FRONT
        order.append(node)
        for neighbour in graph[node]:
            if neighbour not in visited:
                visited.add(neighbour)    # mark when queued, so it is queued only once
                queue.append(neighbour)   # add to the BACK
    return order


def dfs(graph, node, visited=None, order=None):
    if visited is None:
        visited = set()
    if order is None:
        order = []

    visited.add(node)
    order.append(node)
    for neighbour in graph[node]:
        if neighbour not in visited:
            dfs(graph, neighbour, visited, order)   # go deeper first
    return order                                    # nothing left here: backtrack


if __name__ == "__main__":
    graph = {
        "A": ["B", "C"],
        "B": ["A", "D", "E"],
        "C": ["A", "F"],
        "D": ["B"],
        "E": ["B", "F"],
        "F": ["C", "E"],
    }

    start = "A"
    print("BFS:", " -> ".join(bfs(graph, start)))
    print("DFS:", " -> ".join(dfs(graph, start)))
    
