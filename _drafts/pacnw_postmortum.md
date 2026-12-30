---
title: "PacNW Post-Mortem"
date: 2026-11-26
description: "Problems from the 2026 ICPC Pacific Northwest regional"
tags: [algorithms]
---

# PacNW Post-Mortem

Recently competed at the ICPC PacNW regional contest with my teammates Sathvik Prasanna and Aryan Agrawal, team name Icy PCs ([tourist reaction](https://www.youtube.com/watch?v=Tpanst8vTJo&t=22365s)). We placed 1st in Berkeley and 3rd overall under our coach Jelani Nelson. We were off to a slow start due to having technical difficulties with our setup, and initially wrong greedy solutions to M, C, and F, but pulled through in the middle thanks to clean implementations on problems M and L, and ending up spending the last hour on H despite having solutions for B and C, which on hindsight might have cost us the first place finish.

- Final scoreboard [here](https://pnw.na.icpc.global/scoreboard/2026/real/index_D1.html)
- Problems [here](https://pnw.na.icpc.global/problems/2026/real/index.html)

## [A: Agentic Development](https://pnw.na.icpc.global/problems/2026/real/A-Agenticdevelopment-1/A-Agenticdevelopment-1.pdf)

- We can visualize this as a markov chain with three types of edges

- First, let's absorb the probability of failure into the time to complete the task. We can rephrase it as "expected time to receive a verdict", which is either continue to the next node in the chain or restart from the first node.

- Since $$N = 100$$, we may be inspired to try dynamic programming. Let $$E[n]$$ be the expected time to reach the $$n$$-th node, then

  $$E[n+1] = E[n] + T_{\text{verdict}} + P_{\text{restart}} \cdot E[n+1],$$

  rearranging, we get

  $$E[n+1] = E[n] / (1 - P_{\text{restart}}) + T_{\text{verdict}} / (1 - P_{\text{restart}}).$$

  But after playing around, it's not clear how to consider all permutations in faster than $$\Omega(2^N)$$, as we need to keep track of which tasks have already been used and which haven't. The reduced problem:

> There are $$N$$ cards in a deck that we can choose to play in any order. Card $$i$$ multiplies our current score by $$m_i$$, then adds $$t_i$$ to it. Starting with score 0, What is the minimum final score after playing all cards?

- Let's consider the $$N = 2$$ case. We should play $$a$$ before $$b$$ iff

  $$m_b t_a + t_b \le m_a t_b + t_a \iff \frac{m_b - 1}{t_b} \le \frac{m_a - 1}{t_a}.$$

  Let's call the quantity $$(m - 1) / t = P_{\text{restart}} / T_{\text{verdict}}$$ the "slope" of a card.

- This statement also holds if $$a$$ and $$b$$ were two consecutive cards in a deck of $$N > 2$$ cards, i.e. `....ba....` → `....ab....` is optimal (we should always make the swap). However, this is not true if $$b$$ and $$a$$ not consecutive, now it depends on the cards between them.

![poset image](https://codeforces.com/predownloaded/c2/68/c2685559f3fc6741b469b7e106d4b755193fd639.png)
{: .kv-fig .medium}
Poset example {: .kv-cap}


- Let's draw one node for each of the $$N!$$ permutations. Then, if swapping two indices $$b = i$$, $$a = i+1$$ is optimal, let's draw a directed edge from the node `....ab....` to the node `....ba....` The resulting graph is a partially ordered set. As we noted in the previous bullet, there is not always an edge between any two nodes.

- I claim
  1. there exists a unique root (node with in-degree 0)
  2. all nodes in the poset can be reached through some path starting from the root
  3. the root is the permutation sorted in descending order of slope.

  The information that "slope" tells us is extremely local, but as it turns out, it is enough to force a unique global solution.

- One way to construct this path is via bubble sort. Consider the card with the greatest slope, then, we can keep swapping it with the card before it until it becomes the first card. Each adjacent swap exists as an edge in the DAG (since $$i$$ has smaller slope than $$i+1$$ so this swap is optimal). Next, consider the card with the second greatest slope, keeping swapping forward until it becomes the second card in the deck, etc. Note this actually constructs the reverse path, but shows that the "edges of badness" really spans everything.

- I was being imprecise earlier, as there could be multiple cards with the same slope. Our argument only gives that the optimal ordering should be non-increasing in slope. But note that we may make arbitrary adjacent swaps, thus arbitrarily permute, elements within the same slope group, since doing so does not affect our final score:

  $$\frac{m_b - 1}{t_b} = \frac{m_a - 1}{t_a} \iff m_b t_a + t_b = m_a t_b + t_a.$$

  Thus, all nodes with indegree 0 in the poset are valid orderings giving the same final score.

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

## [B: Birds and Bread](https://pnw.na.icpc.global/problems/2026/real/B-Birdsandbread-1/B-Birdsandbread-1.pdf)

- Epsilon implementation details like the NAQ problem, TODO

## [C: Cable Management](https://pnw.na.icpc.global/problems/2026/real/C-Cablemanagement-1/C-Cablemanagement-1.pdf)

- The problem statement is super short so we thought this'd be easy, but a wrong greedy later we realized it might be flows. This ended up being the least solved problem in the set (also in the open division), so maybe it was good not to spend time on it in the last hour, despite thinking we had a solution

- Each data center essentially gives us one constraint we have to satisfy - either its X or Y coordinate must be a cable. We need to satisfy all $$N$$ constraints while turning on the least number of coordinates. This type of combinatorial optimization tastes a lot like flow or matching

- Draw one node for each unique x coordinate, and each unique y coordinate. Construct a graph with 4 layers:
  1. the first layer is the source
  2. the second layer is all the x coordinate nodes
  3. the third layer is all the y coordinate nodes
  4. the fourth layer is the sink.

  Now, for edges: draw an edge from the source to every X coordinate, draw an edge from every Y coordinate to the sink, and for each data center with coordinate $$(x_i, y_i)$$, draw an edge from $$x_i$$ (in the second layer) to $$y_i$$ (in the third layer). Everything capacity 1.

- Now, I claim the answer is just the min-cut in this graph. Note this graph encodes the condition of "X or Y" for each constraint, since at least one of the edges $$(S, X_i)$$, $$(X_i, Y_i)$$, $$(Y_i, T)$$ must be cut. Instead of cutting the data center edge $$(X_i, Y_i)$$, it's at least as good to cut its $$(S, X_i)$$ or $$(Y_i, T)$$ edge - in the feasible solution set (with minimum min-cut), there's always one that doesn't cut a data center edge. Alternatively, make capacity from 2nd to 3rd layer infinity. We just did practice on a very similar problem from [2025 Rocky Mountain regionals](https://rmc25.kattis.com/contests/rmc25/problems/buyingjerseys) the day before, so this construction felt pretty natural.

- Unfortunately, it is not that simple. How to deal with the degenerate case all horizontal cables, or all vertical cables (cables are not connected)? And in fact, this is really the real difficulty of the problem. The thought we had was to use some kind of min-cost min-cut.

- In the set of possible solutions with the minimum min cut, at most two are bad. There is only one all X's solution, and only one all Y's solution. So if there’s at least one good solution in the set of min cut solutions, there’s at least a $$1/3$$ chance of picking it if we pick randomly. This is also somewhat inspired by Aryan's random solution to a recent [practice problem](https://nacentral26.kattis.com/contests/nacentral26d1/problems/vacuumaround).

- Otherwise if the min cut solution consists only of ‘bad’ solutions, the answer is $$X+1$$.

- How do we randomly sample from the set of feasible min cut solutions? A: Randomize the costs for a min-cost min-cut! In particular, we can encode the "cost" for an edge as a fractional capacity: randomly generate a capacity $$[1, N]$$ for each edge, get the sum $$S$$ of all the edges. Still make all middle layer capacities infinity. Then, add $$S$$ to every capacity. Running max-flow on this graph ensures the minimum number of edges is selected, but a random solution in the set of all feasible solutions attaining the minimum min-cut (in number of edges) is drawn each time.

- We can simply run it $$M$$ times, if the min-cut is bad, re-run, if we don’t find any good in $$M$$ times, then output $$X+1$$, otherwise $$X$$. Choose $$M$$ so $$(1 - 1/3)^M \approx 0$$.

- But apparently there's a simpler deterministic solution directly considering the residual graph from a max-flow, apparently it contains all the information we need to construct every single min-cut. This is a sign to do a lot more flows practice for NAC!

## [D: Eins, Zwei, Drei](https://pnw.na.icpc.global/problems/2026/real/D-Einszweidrei-1/D-Einszweidrei-1.pdf)

- Misread for 30 minutes, didn’t realize the directed acyclic graph was a bunch of chains. On general DAG, we should be doing some kind of DP, locally greedy choices are not optimal, it might be worth it for a node to sacrifice itself to reveal child nodes that others on the frontier can use. After reading correctly the problem (as a bunch of chains) the solution is fairly obvious. There's a similar [problem](https://stats.egoi.org/tasks/ovenmasters/) from this year's EGOI.

- It holds more generally that given a bunch of subproblem longest increasing subsequences, we can always interleave them to get the global summed LIS (as long as elements are distinct). The ability to interleave arbitrarily makes the subproblems "independent".

- We can use the standard technique of proving upper bound, then by the above it’s always attainable

## [F: Hue Of My Heritage](https://pnw.na.icpc.global/problems/2026/real/F-Hueofmyheritage-1/F-Hueofmyheritage-1.pdf)

- Really interesting problem, my favorite of the set. Given a tree which is initially infected at the root, every iteration any of its children is infected with probability $$1/2$$, what is the expected number of layers of the tree with at least one infected?

![Looking up](https://raw.githubusercontent.com/timothygao8710/timothygao8710.github.io/master/assets/images/pacnw-2026/looking-up.png){: .kv-fig .medium}

*Looking up*
{: .kv-cap}

- If we look up, things aren't independent, depends on induced virtual tree (red nodes). One thing I said to convince my teammate was: suppose the events that two nodes $$A$$ and $$B$$ are infected are independent, and $$\text{LCA}(A, B)$$ is not the root. Then $$P(A \mid B)$$ should be equal to $$P(A)$$, but given $$B$$ is infected, everything from the root to $$\text{LCA}(A, B)$$ is infected, so the $$P(A \mid B) = (1/2)^{\text{depth of } A - \text{depth of LCA}(A, B)}$$ instead of $$(1/2)^{\text{depth of } A}$$.

![Looking down](https://raw.githubusercontent.com/timothygao8710/timothygao8710.github.io/master/assets/images/pacnw-2026/looking-down.png){: .kv-fig .medium}

*Looking down*
{: .kv-cap}

- The key observation is that if we look down, things are nicely independent. In fact, this same core intuition underlies a lot of tree algorithms, like [DP on trees](https://codeforces.com/gym/106797/problem/B), and solutions to [CF2211E](https://codeforces.com/problemset/problem/2211/E) and [CF2245E](https://codeforces.com/problemset/problem/2245/E). More generally it relates to the intuition that doing things in [reverse](https://codeforces.com/problemset/problem/2239/C) is often easier, even though it might not be the first thing we think of or how the problem was presented.

- For each node, maintain my own DP array of: for every depth for nodes in my subtree, what's the probability that at least one node in (at least) this depth is infected, given I'm infected? This can be easily computed by merging the DP arrays of all my children, taking care to use a global basis of powers of 2 and prefix sums to ensure transitions are sufficiently fast (see code). Once we have the root's DP array, tail sum finishes.

- In fact, this small-to-large is $$O(N)$$ instead of $$N \log(N)$$. Unlike regular small-to-large merging, a set of size $$A$$ and a set of size $$B$$ combine in $$\min(A, B)$$ time into a set of size $$\max(A, B)$$, not $$A + B$$.

<details markdown="1">
<summary>Show / hide code</summary>

```cpp
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;
#define pb push_back
#define sz(x) (int)(x).size()

const ll mod = 998244353;

ll binpow(ll base, ll pow){ // should precompute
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

- Really troll problem

- Make every edge have multiplicity 2, then apply Euler tour theorem

- Scoreboard effect

## [H: Not Regex](https://pnw.na.icpc.global/problems/2026/real/H-Notregex-1/H-Notregex-1.pdf)

- TODO: Hashing

## [J: Peppa's Puddles](https://pnw.na.icpc.global/problems/2026/real/J-Peppaspuddles-1/J-Peppaspuddles-1.pdf)

- Initially feels hard as it can be quickly reduced to the general problem of doing this on a general graph, but this didn’t feel right as it also had a lot of solves

- The edges on the boundaries have nice structure, as they can only point one direction (looking at [extremal elements](https://mathematicalolympiads.wordpress.com/wp-content/uploads/2012/08/putnam-and-beyond.pdf#page=14) of a set is [often](https://atcoder.jp/contests/arc186/tasks/arc186_b) [helpful](https://codeforces.com/contest/2245/problem/D2)). It feels optimal to jump in them first, which lets us reduce to a subproblem. If the first and second puddle both point to each other, it feels optimal to jump in the first puddle, because we can only jump in one of them, and jumping in the first one makes things easier for the rest of the puddles (it's at least as good).

- If we have a `11` for two adjacent puddles, we always jump in the first one, then solve the remaining subproblem (`puddles[1:]`) with the first puddle of the subproblem replaced with a `0`. Otherwise for `00`, `01`, or `10`, we can just ignore the first puddle or jump in it without consequence and continue with the rest / remaining subproblem.

- So as we sweep from left to right, we can make the decision whether to jump in this puddle immediately. This leads a simple for loop solution, maybe half the length of the intended solution, but the intended solution is pretty short as well

- The intended solution is actually equivalent. An upper bound on the answer is for each strongly connected component of size $$N$$ we can get $$\lceil N/2 \rceil$$ jumps, then turns out there is always an ordering which attains the upper bound. The observation there is that SCCs are intervals in the array.

## [L: Televote Resolver](https://pnw.na.icpc.global/problems/2026/real/L-Televoteresolver-1/L-Televoteresolver-1.pdf)

- Implementation problem, quickly realized there were many cases to consider and hard to organize

- Instead, go for a $$N \log(N)$$ or $$N \log^2(N)$$ solution, solve a slightly more general problem, which ends up having a cleaner implementation with fewer edge cases to consider

- For each team, maintain the interval of possibilities, if any intervals of possibilities overlap, then bad, otherwise good, and binary search for the answer (all the teams whose scores are announced just has point interval). The only edge case to consider here is that if `threshold > 1` (more than one team unannounced) we can always do `[a, a + remaining]`, but if `threshold = 1` exactly, the last team is actually uniquely determined to be `[a + remaining, a + remaining]`. In practice, we can sort an event array (or just keep track of the largest two events, avoiding a log factor)

- Ended up being a lot cleaner than the editorial solution to implement, and helped avoid WAs, even though slower

## [M: Tournament Rigging](https://pnw.na.icpc.global/problems/2026/real/M-Tournamentrigging-1/M-Tournamentrigging-1.pdf)

- Wrong greedy: If player 1 faces against player X anyways, if player X is not faced up against they must have paid to lose, might as well lazily pay to lose → not right, this would be true if there is a true skill ordering of players, but it could hold that A loses to B but A wins against C, we can throw A-B to defeat C, instead of having C throw

- The DP solution turns out cleaner than expected, bottom-up is significantly easier to implement, we can explicitly maintain the intervals for each game, and just merge intervals. This is the standard [$$O(N^2)$$ DP on tree](https://atcoder.jp/contests/ndpc/tasks/ndpc2026_f) trick / bijection with all pairs of nodes. This also holds on general tree, although we can also prove the conclusion for just trees of this structure (full binary tree) with e.g., induction

- `dp(l, r, j) = dp(l, (r+l)//2, j) + dp((r+l)//2+1, r, k) + cost to throw if k wins`, over all `k`, WLOG `j` is in the left interval. In practice, for all the nodes in the interval `(l, r)`, we can just iterate over all pairs of `(j, k)` in `(l, (r+l)//2)`, `((r+l)//2+1, r)`, each pair contributes to two possible dp states for the next layer of the tournament tree
