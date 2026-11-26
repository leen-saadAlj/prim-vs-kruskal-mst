# prim-vs-kruskal-mst
import java.util.*;

/*
 * Design and Analysis of Algorithms Project
 * Minimum Spanning Tree: Prim's Algorithm vs Kruskal's Algorithm
 * Team: Nour, Leen, Farah
 *
 * Part 1: small example  -> correctness (both give the same total weight)
 * Part 2: experiments    -> execution time on sparse and dense graphs
 */
public class Main {

    static final int RUNS = 5;   // each test is repeated, then averaged

    public static void main(String[] args) {
        smallExample();
        System.out.println();
        experiment("SPARSE graphs (E = 4V)",
                new int[]{1000, 5000, 10000, 50000, 100000}, false);
        System.out.println();
        experiment("DENSE graphs (E = 50% of V(V-1)/2)",
                new int[]{100, 250, 500, 750, 1000}, true);
    }

    // ---------------- Part 1: correctness on a small graph ----------------
    static void smallExample() {
        System.out.println("===== Part 1: Small example (6 vertices, 9 edges) =====");
        Graph g = new Graph(6);
        g.addEdge(0, 1, 4);
        g.addEdge(0, 2, 3);
        g.addEdge(1, 2, 1);
        g.addEdge(1, 3, 2);
        g.addEdge(2, 3, 4);
        g.addEdge(3, 4, 2);
        g.addEdge(4, 5, 6);
        g.addEdge(3, 5, 5);
        g.addEdge(2, 4, 7);

        List<Edge> p = PrimMST.run(g);
        List<Edge> k = KruskalMST.run(g);
        System.out.println("Prim    MST edges: " + p + "  total = " + total(p));
        System.out.println("Kruskal MST edges: " + k + "  total = " + total(k));
        System.out.println("Same total weight? " + (total(p) == total(k)));
    }

    // ---------------- Part 2: timing experiments ----------------
    static void experiment(String title, int[] sizes, boolean dense) {
        System.out.println("===== " + title + " =====");
        System.out.printf("%-8s %-10s %-14s %-14s %-12s %-8s%n",
                "V", "E", "Prim (ms)", "Kruskal (ms)", "MST weight", "Match");

        for (int V : sizes) {
            long E = dense ? (long) V * (V - 1) / 4 : 4L * V;
            Graph g = Graph.randomConnected(V, E, 42);

            // warm-up (lets the JVM JIT-compile the code before measuring)
            PrimMST.run(g);
            KruskalMST.run(g);

            double primMs = 0, kruskalMs = 0;
            long wp = 0, wk = 0;
            for (int r = 0; r < RUNS; r++) {
                long t0 = System.nanoTime();
                List<Edge> p = PrimMST.run(g);
                long t1 = System.nanoTime();
                List<Edge> k = KruskalMST.run(g);
                long t2 = System.nanoTime();
                primMs += (t1 - t0) / 1e6;
                kruskalMs += (t2 - t1) / 1e6;
                wp = total(p);
                wk = total(k);
            }
            System.out.printf("%-8d %-10d %-14.3f %-14.3f %-12d %-8s%n",
                    V, g.E(), primMs / RUNS, kruskalMs / RUNS, wp, (wp == wk) ? "YES" : "NO");
        }
    }

    static long total(List<Edge> mst) {
        long s = 0;
        for (Edge e : mst) s += e.w;
        return s;
    }
}

/* ======================= Edge ======================= */
class Edge implements Comparable<Edge> {
    final int u, v, w;

    Edge(int u, int v, int w) {
        this.u = u;
        this.v = v;
        this.w = w;
    }

    public int compareTo(Edge other) {
        return Integer.compare(this.w, other.w);
    }

    public String toString() {
        return "(" + u + " - " + v + ", w=" + w + ")";
    }
}

/* ======================= Graph ======================= */
class Graph {
    final int V;
    final List<Edge> edges = new ArrayList<>();        // used by Kruskal
    final List<List<Edge>> adj = new ArrayList<>();    // used by Prim

    Graph(int V) {
        this.V = V;
        for (int i = 0; i < V; i++) adj.add(new ArrayList<>());
    }

    void addEdge(int u, int v, int w) {
        Edge e = new Edge(u, v, w);
        edges.add(e);
        adj.get(u).add(e);
        adj.get(v).add(e);
    }

    int E() {
        return edges.size();
    }

    // random CONNECTED graph: random spanning tree first, then extra random edges
    static Graph randomConnected(int V, long E, long seed) {
        long maxEdges = (long) V * (V - 1) / 2;
        if (E > maxEdges) E = maxEdges;
        if (E < V - 1) E = V - 1;

        Random rnd = new Random(seed);
        Graph g = new Graph(V);
        HashSet<Long> used = new HashSet<>();

        for (int v = 1; v < V; v++) {
            int u = rnd.nextInt(v);
            used.add(key(u, v));
            g.addEdge(u, v, 1 + rnd.nextInt(1000));
        }
        while (g.E() < E) {
            int u = rnd.nextInt(V), v = rnd.nextInt(V);
            if (u == v) continue;
            if (used.add(key(u, v))) g.addEdge(u, v, 1 + rnd.nextInt(1000));
        }
        return g;
    }

    private static long key(int a, int b) {
        int x = Math.min(a, b), y = Math.max(a, b);
        return ((long) x << 32) | y;
    }
}

/* ======================= Prim's Algorithm =======================
 * Grows ONE tree from vertex 0 using a min-heap (PriorityQueue).
 * Time: O(E log V)   Space: O(V + E)
 */
class PrimMST {
    static List<Edge> run(Graph g) {
        List<Edge> mst = new ArrayList<>();
        boolean[] inTree = new boolean[g.V];
        PriorityQueue<Edge> pq = new PriorityQueue<>();

        visit(g, 0, inTree, pq);

        while (!pq.isEmpty() && mst.size() < g.V - 1) {
            Edge e = pq.poll();                       // cheapest crossing edge
            if (inTree[e.u] && inTree[e.v]) continue; // would form a cycle
            mst.add(e);
            int next = inTree[e.u] ? e.v : e.u;
            visit(g, next, inTree, pq);
        }
        return mst;
    }

    private static void visit(Graph g, int v, boolean[] inTree, PriorityQueue<Edge> pq) {
        inTree[v] = true;
        for (Edge e : g.adj.get(v)) {
            int other = (e.u == v) ? e.v : e.u;
            if (!inTree[other]) pq.add(e);
        }
    }
}

/* ======================= Union-Find =======================
 * Path compression + union by rank -> almost O(1) per operation.
 */
class UnionFind {
    private final int[] parent, rank;

    UnionFind(int n) {
        parent = new int[n];
        rank = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;
    }

    int find(int x) {
        while (parent[x] != x) {
            parent[x] = parent[parent[x]];
            x = parent[x];
        }
        return x;
    }

    boolean union(int a, int b) {
        int ra = find(a), rb = find(b);
        if (ra == rb) return false;                // same set -> cycle
        if (rank[ra] < rank[rb]) { int t = ra; ra = rb; rb = t; }
        parent[rb] = ra;
        if (rank[ra] == rank[rb]) rank[ra]++;
        return true;
    }
}

/* ======================= Kruskal's Algorithm =======================
 * Sort all edges, add the smallest edge that does not form a cycle.
 * Time: O(E log E) = O(E log V)   Space: O(V + E)
 */
class KruskalMST {
    static List<Edge> run(Graph g) {
        List<Edge> mst = new ArrayList<>();
        Edge[] sorted = g.edges.toArray(new Edge[0]);
        Arrays.sort(sorted);

        UnionFind uf = new UnionFind(g.V);
        for (Edge e : sorted) {
            if (uf.union(e.u, e.v)) {
                mst.add(e);
                if (mst.size() == g.V - 1) break;
            }
        }
        return mst;
    }
}