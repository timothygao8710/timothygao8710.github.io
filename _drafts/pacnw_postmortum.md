PacNW Post-morterm

Recently competed at the ICPC PacNW regional contest with my teammates Sathvik Prasanna and Aryan Agrawal, team name Icy PCs (tourist reaction). We placed 1st in Berkeley and 3rd in the Pacific Northwest region of North America, under our coach Jelani Nelson. We were off to a slow start due to having technical difficulties with our setup, and initially wrong greedy solutions to M, C, and F, but pulled through in the middle thanks to clean implementations on problems M and L, and ending up spending the last hour on H despite having solutions for B and C — which on hindsight might have cost us the first place finish.  

Final scoreboard here: https://pnw.na.icpc.global/scoreboard/2026/real/index_D1.html
Problems here: https://pnw.na.icpc.global/problems/2026/real/index.html

A:

- We can visualize this as a markov chain with three types of edges
- First, absorb the probability of failure into the time to complete the task, we can rephrase it as "expected time to receive a verdict", which is either continue to the next node in the chain or restart from the first node.
- Since N = 100, we may be inspired to try dynamic programming. Let E[n] be the expected time to reach the n-th node, then E[n+1] = E[n] + T_verdict + P_restart * E[n+1], rearranging, we get E[n+1] = E[n] * (1 - P_restart) + T_verdict / (1 - P_restart). But after playing around with the DP for a while, it's not clear how to consider all permutations in faster than Ω(2^N), as we need to keep track of which tasks have already been used and which have not. The reduced problem we are trying to solve is the following:

| There are N cards in a deck that we can choose to play in any order. Card i multiplies our current score by m_i, then adds t_i to it. Starting with score 0, What is the minimum final score after playing all cards?

- Let's consider the N = 2 case. We should play a before b iff m_b * t_a + t_b <= m_a * t_b + t_a <=> (m_b - 1) / t_b <= (m_a - 1) / t_a. Let's call the quantity (m - 1) / t = P_restart / T_verdict the "slope" of a card.

- Note this statement also holds if a and b were two consecutive cards in a deck of N > 2 cards, i.e. ....ba.... -> ....ab.... is optimal. Note that however, our argument breaks down if b and a were not consecutive, wether we should swap them now depends on the cards between them.

[poset image](https://codeforces.com/predownloaded/c2/68/c2685559f3fc6741b469b7e106d4b755193fd639.png)

- Let's draw a node for each of the N! permutations. Then, if swapping two indices a = i, b = i+1 is optimal, let's draw a directed edge from the node of ....ab.... to the node of ....ba.... This creates a partially ordered set. As we noted in the previous bullet, there is not always an edge between any two nodes.

- I claim 1) there exists a unique root (node with in-degree 0) 2) all nodes in the poset can be reached through some path starting from the root 3) the root is the permutation sorted in descending order of slope. The information that "slope" tells us is extremely local, but as it turns it, it is enough to force a unique global solution. 

- Due to (2), the answer is just (3) because everything else is less optimal than it.

- One way to construct this path is via bubble sort. Consider the card with the greatest slope, then, we can keep swapping it with the card before it until it becomes the first card. Each adjacent swap exists as an edge in the DAG (i has smaller slope than i+1 so this swap is optimal). Next, consider the card with the second greatest slope, keeping swapping forward until it becomes the second card in the deck, etc. 

- I was being imprecise earlier, as there could be multiple cards with the same slope. Our argument only gives that the optimal ordering should be non-increasing in slope. But note that we may make arbitrary adjacent swaps, thus arbitrarily permutate, elements within the same slope group, since doing so does not affect our final score ((m_b - 1) / t_b == (m_a - 1) / t_a <=> m_b * t_a + t_b == m_a * t_b + t_a). Thus, all nodes with indegree 0 in the poset are valid answers giving the same final score.

- Show code - Hide code - 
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


B:
- We only read in the last hour, scoreboard effect, 

C:
- Initially wrong greedy, super short problem statement, thought it would be easy
- Combinatorial optimization provblem can be solved with some kind of flow or matching algorithm
- Just did practice on a similar problem from 2025 Rocky Mountain regionals (problem B) the day before
- Constructed the following graph

0 -> each coordinate -> each data center (gets 2 from the previously layer) -> 1

- It’s *almost* a max matching. How to deal with the degenerate case all X, all Y
- Notice min cost max flow gives us the minimum cost solution among all solutions with the same max flow / min cut
- In the set of possible solutions with the minimum min cut, at most two are bad. So if there’s at least one good solution in the set of min cut solutions, there’s at least a 1/3 change of picking it if we pick randomly
- Otherwise if the min cut solution consists only of ‘bad’ solutions, the answer is X+1
- How do we randomly sample from the set of feasible min cut solutions? A: randomize the costs for a min cost max flow! We can simple run it N times, if bad, re-run, if we don’t find any good in N times, then output X+1, otherwise X

- Editorial — maximum matching, which is a flow problem on a bipartite graph, ends up being the same thing we constructed

D:
- Misread for an hour, didn’t realize the DAG was a bunch of chains. On general DAG, we should be doing some kind of DP, locally greedy choices are not optimal, it might be worth it for a node to sacrifice itself to reveal child nodes that others on the frontier can use. After reading correctly the problem (as a bunch of chains) the solution is fairly obvious
- It holds more generally that a bunch of subproblem LIS’s, we can always interleave them to get the global summed LIS (including the general DAG version)
- We can use the standard technique of proving upper bound, then by ^ it’s always attainable

F: - really interesting problem, solve on the way back. Given a tree which is initially infected at the root, every iteration any of its children Is infected with probability 1/2, what is the expected number of layers of the tree with at least one infected?

J:
- Initially feels hard as it can be quickly reduced to the general problem of doing this on a general graph, but this didn’t feel right as it also had a lot of solves
- Edges have nice structure, they can only point one direction, feels optimal to jump in them first, and can reduce to a subproblem. If the first and second puddle both point to each other, it feels optimal to jump in the first puddle, we can only jump in one of them, and jumping in the first one makes things easier for the rest of the puddles
- Other cases (01, 10, 00) — ~we can just do it later (A[I] == 0 || B[I] == 0)
- Turns out can be extended to a simple for loop solution, maybe half the length of the editorial, but the editorial solution is pretty short as well
- The editorial solution is actually equivalent, for each SCC 1/2, then turns out there is always an ordering which attains the upper bound. The observation there is that SCCs are intervals in the array

G:
- Really troll problem
- Make every edge have multiplicity 2

L:
- Edge cases galore, quickly realized there were many cases to consider and hard to organize
- N log(N) or N log^2(N) solution, solve a slightly more general problem, which ends up having a cleaner implementation with less edge cases to consider
- For each team, maintain the interval of possibilities, if any intervals of possibilities overlap, then bad, otherwise good, and binary search for this. The only edge case to consider here is that to the left of the threshold, if threshold > 1 we can always do [a, a + rem], but if threshold = 1 exactly, the last team is actually uniquely determined to be [a + rem, a + rem]. In practice, we can sort an event array (or just keep track of the largest two events, avoiding a log factor)
- Ended up being a lot cleaner than the editorial solution to implement, and helped avoid WAs

M:
- Wrong greedy: If player 1 faces against player X anyways, if player X is not faced up against they must have paid to lose, might as well lazily pay to lose —> not right, this would be true if there is a true skill ordering of players, but it could hold that A loses to B but A wins against C, we can throw A-B to defeat C, instead of having C throw
- Clean DP solution, bottom-up turns out to be a ton easier, significantly easier to implement, we can explicitly maintain the intervals for each game, and just merge intervals
- Standard O(N^2) DP on tree trick, bijection with all pairs of nodes. This also holds on a full binary tree, although we can also prove the conclusion for just trees of this structure with e.g., induction
- dp(l, r, j) = dp(l, (r+l)//2, j), dp((r+l)//2+1, r, k) + cost to throw if k wins, over all k, WLOG i is in the left interval. In practice, for all the nodes in the interval (l, r), we can just iterate over all pairs of (I, j) in (l, (r+l)//2), ((r+l)//2+1, r), each contributes to two possible dp states for the next layer of the tournament tree
