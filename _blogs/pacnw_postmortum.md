---
title: "PacNW Post-Mortem"
date: 2026-11-26
description: "Problems from the 2026 ICPC Pacific Northwest regional"
tags: [algorithms]
---

# PacNW Post-Mortem

Last week at ICPC regionals, my team placed 1st at Berkeley and 3rd overall, among 124 teams from 33 schools. I'm particularly proud of our team name, Icy PCs, which we thought of literally within 10 seconds of having to come up with a team name. Actually we had specifically requested "🥶🥶 PCs" to exemplify who we are as programmers, but were [unfortunately](https://raw.githubusercontent.com/timothygao8710/timothygao8710.github.io/master/assets/images/pacnw-2026/sadge.png) denied. Inspired by [Bruce Merry's ICPC Post-Mortems](https://blog.brucemerry.org.za/2025/01/icpc-world-finals-2024-solutions.html), this is the perfect excuse to make my blogs page a little longer. 

## [A: Agentic Development](https://pnw.na.icpc.global/problems/2026/real/A-Agenticdevelopment-1/A-Agenticdevelopment-1.pdf)

We have a markov chain with three types of edges. First, let's absorb the probability of failure into the time to complete the task, instead consider a "expected time to receive verdict", which is either continue to the next node in the chain or restart from the first node. Let $$E[n]$$ be the expected time to reach the $$n$$-th node, then $$E[n+1] = E[n] + T_{\text{verdict}} + P_{\text{restart}} \cdot E[n+1],$$ rearranging, we get $$E[n+1] = E[n] / (1 - P_{\text{restart}}) + T_{\text{verdict}} / (1 - P_{\text{restart}}).$$ So the reduced problem is now:
> There are $$N$$ cards in a deck that we can choose to play in any order. Card $$i$$ multiplies our current score by $$m_i$$, then adds $$t_i$$ to it. Starting with score 0, What is the minimum final score after playing all cards?

As the constraints are small we may be tricked to try dynamic programming, but after playing around, it's not clear how to do better than $$\Omega(2^N)$$, as we need to keep track of which tasks have already been used and which haven't.

Let's consider the smallest $$N = 2$$ case. We should play $$a$$ before $$b$$ iff

  $$m_b t_a + t_b \le m_a t_b + t_a \iff \frac{m_b - 1}{t_b} \le \frac{m_a - 1}{t_a}.$$

Let's call the quantity $$(m - 1) / t = P_{\text{restart}} / T_{\text{verdict}}$$ the "slope" of a card. If $$a$$ and $$b$$ were two *consecutive* cards in a deck of $$N > 2$$ cards, we should also play the greater slope first, `....ba....` → `....ab....` is optimal. However, if $$b$$ and $$a$$ not consecutive, wether we should swap them now it depends on the cards in between.

Let's draw one node for each of the $$N!$$ permutations. Then, if swapping two indices $$b = i$$, $$a = i+1$$ is optimal, or equivalently if $$b$$ has strictly smaller slope, let's draw a directed edge from the node `....ab....` to the node `....ba....` The resulting graph is a *partially* ordered set. I claim that
  1. The nodes with in-degree 0 are exactly the permutations non-increasing in slope, and all these attain the same minima
  2. All nodes in the poset can be reached through some path starting from these

To see this, consider bubble sort. Consider the card with the greatest slope. We can keep swapping it with the card before it until it becomes the first card. Since each time we swap a smaller-sloped card $$i$$ with a larger-sloped card $$i+1$$, the swap is optimal and the desired edge exists in the poset. Next, consider the card with the second greatest slope, keep swapping forward until it becomes the second card in the deck, etc, etc, etc. Starting from any permutation, we can make a series of justified adjacent swaps until it is non-increasing in slope - i.e., following the path upwards to an in-degree 0 node. The "edges of badness" really spans everything. In the case where there are multiple cards with the same slope, we may arbitrarily make adjacent swaps / arbitrarily permute elements within a same-slope subarray, since doing so does not affect our final score: $$\frac{m_b - 1}{t_b} = \frac{m_a - 1}{t_a} \iff m_b t_a + t_b = m_a t_b + t_a.$$ Thus, all nodes with in-degree 0 in the poset are valid permutations attaining the same minimal EV, so we may use any to calculate the final answer.

<details markdown="1">
<summary>Show / hide code</summary>

```cpp
#include <bits/stdc++.h>
using namespace std;

void run_testcase(){
    int N; cin >> N;
    vector<pair<double, double>> tasks(N); // T_verdict, P_restart
    int bad = 0;
    for(int i = 0; i<N; i++){
        double time, success, fail, corrupt;
        cin >> time >> success >> fail >> corrupt;
        tasks[i] = {time / (1 - fail / (success + fail + corrupt)), corrupt / (success + corrupt)};
        if(success == 0) bad = 1;
    }

    if(bad){
        cout << "impossible\n"; return; // cooked
    }

    sort(tasks.begin(), tasks.end(), [](pair<double, double> a, pair<double, double> b){
        return a.second / a.first > b.second / b.first;
    });

    double En = 0;
    for(auto [T_verdict, P_restart] : tasks){
        En = (En + T_verdict) / (1 - P_restart);
    }
    cout << fixed << setprecision(16) << En << '\n';
}

int main(){
  ios_base::sync_with_stdio(false); cin.tie(0);

  int T = 1;
  cin >> T;
  while(T--){
    run_testcase();
  }

  return 0;
}
```

</details>

## [C: Cable Management](https://pnw.na.icpc.global/problems/2026/real/C-Cablemanagement-1/C-Cablemanagement-1.pdf)

The problem statement is super short so we thought it'd be easy, but one wrong greedy later we realized we were very wrong. Each data center essentially gives us one constraint to satisfy - either its X or Y coordinate must be a cable line. We need to satisfy all $$N$$ constraints while turning on the least number of coordinates. This type of combinatorial optimization smells a lot like flow or matching:

Draw one node for each unique x coordinate, and each unique y coordinate. Let's construct a graph with 4 layers:

  1. the first layer is the source
  2. the second layer is all the x coordinate nodes
  3. the third layer is all the y coordinate nodes
  4. the fourth layer is the sink.

Now, draw an edge from the source to every X coordinate, draw an edge from every Y coordinate to the sink, and for each data center with coordinate $$(x_i, y_i)$$, draw an edge from $$x_i$$ (in the second layer) to $$y_i$$ (in the third layer). Everything capacity 1.

Now, I claim the answer is just the min-cut in this graph. Note this graph encodes the condition of "X or Y" for each constraint, since at least one of the edges $$(S, X_i)$$, $$(X_i, Y_i)$$, $$(Y_i, T)$$ must be cut. Instead of cutting the data center edge $$(X_i, Y_i)$$, it's at least as good to cut its $$(S, X_i)$$ or $$(Y_i, T)$$ edge - in the feasible solution set (with minimum min-cut), there's always one that doesn't cut a data center edge. Alternatively, make capacity from 2nd to 3rd layer infinity. We just did practice on a very similar problem from [2025 Rocky Mountain regionals](https://rmc25.kattis.com/contests/rmc25/problems/buyingjerseys) the day before, so this construction felt pretty natural.

Unfortunately, it is not that simple. How to deal with the degenerate case all horizontal cables, or all vertical cables (cables are not connected)? And in fact, this is really the real difficulty of the problem. We didn't get to implement this as we spent our last hour on H, but our idea was to use some kind of "min-cost" min-cut.

In the set of possible solutions with the minimum min cut, at most two are bad. There is only one all X's solution, and only one all Y's solution. So if there’s at least one good solution in the set of min cut solutions, there’s at least a $$1/3$$ chance of picking it if we pick randomly. This is also somewhat inspired by my teammate Aryan's random solution to a recent [practice problem](https://nacentral26.kattis.com/contests/nacentral26d1/problems/vacuumaround). Otherwise if the min cut solution consists only of ‘bad’ solutions, the answer is $$X+1$$. 

How do we randomly sample from the set of feasible min cut solutions? A: Randomize the costs for a min-cost min-cut! In particular, we can encode the "cost" for an edge as a sort of second element of a pair: randomly generate a capacity $$[1, N]$$ for each edge, get the sum $$S$$ of all the edges. Still make all middle layer capacities infinity. Then, add $$S$$ to every capacity. Running max-flow on this graph ensures the minimum number of edges is selected, but a random solution in the set of all feasible solutions attaining the minimum min-cut (in number of edges) is drawn each time. We can simply run it $$M$$ times, if the min-cut is bad, re-run, if we don’t find any good solution after $$M$$ runs, output $$X+1$$, otherwise output $$X$$. Choose $$M$$ so $$(1 - 1/3)^M \approx 0$$. The intended solution directly considers the residual graph from max-flow, which is deterministic, faster, and a lot cleaner!

## [D: Eins, Zwei, Drei](https://pnw.na.icpc.global/problems/2026/real/D-Einszweidrei-1/D-Einszweidrei-1.pdf)

I misread this problem for 30 minutes, trying to solve it on a general directed acyclic graph, not realizing the DAG in the problem is a bunch of chains. On general DAG, we should be doing some kind of DP, locally greedy choices are not optimal, as it might be worth it for a node to sacrifice itself to reveal child nodes that others on the frontier can use. After reading the problem correctly, the solution is fairly apparent, it reminded me of a similar [problem](https://stats.egoi.org/tasks/ovenmasters/) from this year's EGOI. The main observation is basically given a bunch of arrays, we can always interleave them to get an array whose longest increasing subsequence includes all the elements of the LIS's of the merged arrays (all elements are distinct in the problem). The ability to interleave arbitrarily makes the subproblems "independent". We can easily prove this is the upper bound, and the rest is just implementation, being careful with the elements not selected to be included in the global LIS.

## [F: Hue Of My Heritage](https://pnw.na.icpc.global/problems/2026/real/F-Hueofmyheritage-1/F-Hueofmyheritage-1.pdf)

This was a really cool problem. Given a tree which is initially infected at the root, every iteration any of its children is infected with probability $$1/2$$, what is the expected number of layers of the tree with at least one infected?

![Looking up](https://raw.githubusercontent.com/timothygao8710/timothygao8710.github.io/master/assets/images/pacnw-2026/looking-up.png){: .kv-fig .medium}

*Looking up*
{: .kv-cap}

If we look up, things aren't independent, the probability that some set of nodes is infected depends on its induced [virtual tree](https://usaco.guide/plat/VT) (red nodes). One thing I said to convince my teammate was: suppose the events that two nodes $$A$$ and $$B$$ are infected are independent, and $$\text{LCA}(A, B)$$ is not the root. Then $$P(A \mid B)$$ should be equal to $$P(A)$$, but given $$B$$ is infected, everything from the root to $$\text{LCA}(A, B)$$ is infected, so the $$P(A \mid B) = (1/2)^{\text{depth of } A - \text{depth of LCA}(A, B)}$$ instead of $$(1/2)^{\text{depth of } A}$$. 

![Looking down](https://raw.githubusercontent.com/timothygao8710/timothygao8710.github.io/master/assets/images/pacnw-2026/looking-down.png){: .kv-fig .medium}

*Looking down*
{: .kv-cap}

The key observation is that if we look down, things are nicely independent. Looking down from an infected node, what happens in each of its children's subtrees is independent of what happens in every other child's subtree. In fact, this same core intuition underlies a lot of tree algorithms, like [DP on trees](https://codeforces.com/gym/106797/problem/B), and solutions to [CF2211E](https://codeforces.com/problemset/problem/2211/E) and [CF2245E](https://codeforces.com/problemset/problem/2245/E). More generally it relates to the intuition that doing things in [reverse](https://codeforces.com/problemset/problem/2239/C) is often easier, even though it might not be the first thing we think of or how the problem was presented.

For each node, maintain my own DP array of: for every depth of nodes in my subtree, what's the probability that at least one node at this depth is infected, given that I'm infected? This can be easily computed by merging the DP arrays of all my children. Naively this runs in $$O(N^2)$$, but we can use [small-to-large merging](https://usaco.guide/plat/merging) to speed this up, which requires us to store all probabilities relative to the root instead of relative to the current node, so we don't have to touch a child's DP array when moving up a level. Once we have the root's DP array, at each depth we have the probability that at least one node is infected so applying tail sum finishes. Interestingly, this small-to-large is $$O(N)$$ instead of the usual $$N \log(N)$$, because unlike regular small-to-large merging, a set of size $$A$$ and a set of size $$B$$ combine in $$\min(A, B)$$ time into a set of size $$\max(A, B)$$, not size $$A + B$$ (!)

<details markdown="1">
<summary>Show / hide code</summary>

```cpp
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;
#define pb push_back
#define sz(x) (int)(x).size()

const ll mod = 998244353;

ll binpow(ll base, ll pow){ // should precompute this
    ll ret = 1; base %= mod;
    for(; pow > 0; pow >>= 1){
        if(pow & 1) ret = ret * base % mod;
        base = base * base % mod;
    }
    return ret;
}

ll inv(ll a){
    return binpow(a, mod-2);
}

void run_testcase(){
    int N; cin >> N;

    vector<vector<int>> adj(N, vector<int>());
    vector<vector<ll>> dp(N, vector<ll>());

    for(int i = 1; i<N; i++){
        int p; cin >> p; --p; adj[p].pb(i);
    }

    auto comb = [&](vector<ll>& a, vector<ll>& b, int cur_dep){
        if(sz(a) < sz(b)) swap(a, b);

        for(int i = 0; i<min(sz(a), sz(b)); i++){
            ll rel_a = a[sz(a)-1-i] * binpow(2, cur_dep) % mod;
            ll rel_b = b[sz(b)-1-i] * binpow(2, cur_dep) % mod;

            a[sz(a)-1-i] = 1 - (1 - rel_a) * (1 - rel_b) % mod;
            a[sz(a)-1-i] *= binpow(inv(2), cur_dep);
            a[sz(a)-1-i] %= mod;
        }

        return move(a);
    };

    auto dfs = [&](auto&& dfs, int u, int d) -> void {
        for(int n : adj[u]){
            dfs(dfs, n, d + 1);
            dp[u] = comb(dp[u], dp[n], d);
        }
        dp[u].pb(binpow(inv(2), d));
    };

    dfs(dfs, 0, 0);

    // tail sum: sum up probability of at least i
    ll S = 0;
    for(int i = 0; i<sz(dp[0]); i++){
        S += dp[0][i]; S %= mod;
    }
    cout << (S + mod) % mod << '\n';
}

int main(){
  ios_base::sync_with_stdio(false); cin.tie(0);

  int T = 1;
  cin >> T;
  while(T--){
    run_testcase();
  }

  return 0;
}
```

</details>

## [G: Lake Viewing](https://pnw.na.icpc.global/problems/2026/real/G-Lakeviewing-1/G-Lakeviewing-1.pdf)

We can just make every edge have multiplicity 2, then apply Euler tour theorem, so the problem just reduces to checking is the graph is connected. This problem was a classic example of the scoreboard effect, it had no solves until 2 hours in, it looks hard from a quick scan so many teams chose to solve other problems instead, and because it had no solves people thought it was actually hard.

## [J: Peppa's Puddles](https://pnw.na.icpc.global/problems/2026/real/J-Peppaspuddles-1/J-Peppaspuddles-1.pdf)

The edges on the boundaries have nice structure, as they can only point one direction (and looking at [extremal elements](https://mathematicalolympiads.wordpress.com/wp-content/uploads/2012/08/putnam-and-beyond.pdf#page=28) of a set is [often](https://atcoder.jp/contests/arc186/tasks/arc186_b) [helpful](https://codeforces.com/contest/2245/problem/D2)). It feels optimal to jump in them first, which lets us reduce to a subproblem. If the first and second puddle both point to each other, it feels optimal to jump in the first puddle, because we can only jump in one of them, and jumping in the first one makes things easier for the rest of the puddles (it's at least as good). Indeed, we can prove if we have a `11` for two adjacent puddles, we always jump in the first one, then solve the remaining subproblem (`puddles[1:]`) with the first puddle of the subproblem replaced with a `0`. Otherwise for `00`, `01`, or `10`, we can just ignore the first puddle or jump in it without consequence and continue with the rest / remaining subproblem. So as we sweep from left to right, we can make the decision whether to jump in this puddle immediately. This leads a simple for loop solution, maybe half the length of the intended solution, but the intended solution is pretty short as well: observe that the SCCs are just intervals of puddles with bidirectional edges between every adjacent pair. For each SCC of size $$M$$, an upper bound is $$\lceil M/2 \rceil$$ jumps, since we can jump in at most one puddle from each adjacent pair, and this can be achieved by jumping in every other puddle within each SCC and processing the SCCs in reverse topological order, so the answer is just N - sum of ceil(length of run of 1s / 2) over all runs of ones. We can also easily show that the two solutions are equivalent.

## [L: Televote Resolver](https://pnw.na.icpc.global/problems/2026/real/L-Televoteresolver-1/L-Televoteresolver-1.pdf)

This is an implementation problem, requiring being careful with casework / edge-cases. We went for an alternative $$N \log(N)$$ or $$N \log^2(N)$$ solution, which solves a slightly more general problem but ends up having a cleaner implementation and less cases to consider. Let's binary search for the answer, and for each team, maintain its interval of possible scores (all the teams whose scores are already announced just has point interval), then the answer is good iff intervals of possibilities don't overlap. The only edge case to consider here is that if answer < N-1 (more than one team unannounced) we can always do `[a, a + remaining free points]`, but if answer = N-1 exactly, the last team is actually uniquely determined to be `[a + remaining free points, a + remaining free points]`. In practice, we can sort an event array (or just keep track of the largest two events, avoiding a log factor). In practice this ended up being easier than the intended solution to implement, and helped avoid WAs, even though it is slower.

## [M: Tournament Rigging](https://pnw.na.icpc.global/problems/2026/real/M-Tournamentrigging-1/M-Tournamentrigging-1.pdf)

We initially thought of a wrong greedy solution: if with no rigging player 1 faces against player X, but with rigging player 1 doesn't face player X, then player X must have been paid to lose at some point, so we might as well lazily pay them to lose once they have to (when facing player 1). This is not right, as it assumes a true skill ordering of all the players, but it could hold that A loses to B, A wins against C, but C wins against B. Say A faces the victor of B-C and we want to rig A to lose against 1, then instead of lazily rigging the 1-A fight, we can instead rig the B-C fight, causing B to win and later beat A, then rig the 1-B fight, and the cost to bribe B + C might be less than the cost to bribe A.

Instead we did DP, which is cleaner than expected to implement bottom-up. Let `dp(l, r, j)` be the cheapest cost for person `j` to be the winner at the time when everyone in the interval `l` to `r` is reduced to one victor (note the interval length is always a power of 2), then the transition is `dp(l, r, j) = dp(l, (r+l)//2, j) + dp((r+l)//2+1, r, k) + cost to bribe k if k wins against j`, minimized over all `k`, where WLOG `j` is in the left interval. When implementing, for all nodes in the interval `[l, r]`, we can just iterate over all pairs of `(j, k)` for j in `[l, (r+l)//2]`, k in `[(r+l)//2+1, r]`, each pair contributes to two possible dp states (j wins or k wins) for the next layer of the tournament tree. While there's more than one interval remaining, we just merge each consecutive pair of intervals following this rule. This is fast enough from the standard [$$O(N^2)$$ DP on tree](https://atcoder.jp/contests/ndpc/tasks/ndpc2026_f) trick, which can be seen through bijection with counting all pairs of nodes. This trick also holds on general tree, although we can also prove the conclusion for just trees of this structure (full binary) with e.g., induction.
