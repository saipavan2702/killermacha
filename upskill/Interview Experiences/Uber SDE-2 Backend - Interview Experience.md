Tags: #upskill #interviews/uber
Map: [[Upskill/Mock Interviews|Mock Interviews]] · [[Upskill/Interview Quick Notes|Interview Quick Notes]]

# Uber SDE-2 Backend — Interview experience

**Reported outcome** · Not selected  
**Source** · [u/nian2326076 on r/LeetcodeChallenge](https://www.reddit.com/r/LeetcodeChallenge/comments/1rlxyg4/my_uber_sde2_interview_experience_not_selected/)

> [!note] How to use this account
> The author linked to [PracHub](https://prachub.com/companies/uber?sort=hot). Several readers questioned whether the post was promotional. The interview details are unverified, and the thread leaves the location and interview format unclear. Treat the four prompts as practice material. The walkthroughs, tests and exercises below are study suggestions.

| Round | Reported task | What to recognize |
| --- | --- | --- |
| [[#1. Screening — Dynamic islands\|1 · DSA]] | Count islands after each land insertion | Connectivity changes one cell at a time |
| [[#2. Problem solving — Optimal BST\|2 · Algorithms]] | Minimize weighted search depth | Each root splits a sorted interval |
| [[#3. API design — Employee hierarchy\|3 · API design]] | Support three operations, two in constant time | Choose the lookup direction from the API |
| [[#4. High-level design — Single-node cache\|4 · HLD]] | Design a concurrent in-memory cache | A cache hit can modify shared state |

## 1. Screening — Dynamic islands

**Reported prompt** · A variation of Number of Islands II. Activate cells incrementally and report the connected component count after each update. The author used disjoint set union (DSU) with path compression and union by rank.

### Walk through a merge

Assume four-directional adjacency. Start with an empty 2 × 2 grid.

| Add | Island count | Why |
| --- | ---: | --- |
| (0, 0) | 1 | First land cell |
| (1, 1) | 2 | Diagonal cells are separate |
| (0, 1) | 1 | The new cell bridges two islands |
| (1, 0) | 1 | Its two neighbors already belong to one island |
| (1, 0) | 1 | Duplicate insertion |

Give each cell an ID using `row * columns + column`. On first activation, create a singleton and increment the count. Try to union it with each active neighbor. **Decrement only when two different roots merge.** That explains why the fourth insertion leaves one island.

For N grid cells and Q updates, array initialization takes O(N), followed by O(Q α(N)) amortized time and O(N) space. For a huge sparse grid, store only active IDs in maps.

### Practice

- [ ] [547 · Number of Provinces](https://leetcode.com/problems/number-of-provinces/) — implement find and union from scratch.
- [ ] [305 · Number of Islands II](https://leetcode.com/problems/number-of-islands-ii/) · [GFG alternative](https://www.geeksforgeeks.org/problems/number-of-islands/1) — closest match. Test bridges and duplicates.
- [ ] [827 · Making A Large Island](https://leetcode.com/problems/making-a-large-island/) — combine sizes of distinct neighboring components.

Read [CP-Algorithms on DSU](https://cp-algorithms.com/data_structures/disjoint_set_union.html) for the two optimizations and their complexity.

## 2. Problem solving — Optimal BST

**Reported prompt** · Given distinct words with positive costs, build a binary search tree whose inorder traversal is lexicographically sorted. Minimize the sum of each word’s cost multiplied by its depth plus one. The root has depth zero. The author described this as the hardest round.

### Reproduce the example

~~~text
          banana (2)
          /        \
     apple (3)    cherry (4)
~~~

The root contributes 2. Its children contribute 6 and 8, giving **16**. Why can the cheapest word be an optimal root? Putting banana in the middle keeps both expensive words just one edge away.

| Root | Best achievable cost |
| --- | ---: |
| apple | 3 + 2×4 + 3×2 = 17 |
| banana | 2 + 2×3 + 2×4 = 16 |
| cherry | 4 + 2×3 + 3×2 = 16 |

Cherry ties. Both trees satisfy the stated objective.

### Derive the interval DP

1. Sort **word–cost pairs** together. Choosing root k fixes which words go left and right.
2. Let dp[i][j] be the cheapest tree for the inclusive interval i through j, with its own root at depth zero.
3. Attaching either subtree to k increases every descendant’s depth by one. Each descendant pays its cost once more, and k pays its own cost once. Together that is the entire interval sum, regardless of k.

~~~text
dp[i][j] = 0                                          if i > j
dp[i][j] = sum(i, j) + min over k in [i, j] of
                       (dp[i][k-1] + dp[k+1][j])      otherwise
~~~

Use prefix sums for O(1) interval costs. Fill shorter intervals first. O(n²) intervals × O(n) roots gives **O(n³) time and O(n²) space**. To return the actual tree, record the winning k for every interval and recursively rebuild both children.

### Practice

- [ ] [Matrix Chain Multiplication](https://www.geeksforgeeks.org/problems/matrix-chain-multiplication0303/1) — learn the interval and split loops.
- [ ] [1547 · Minimum Cost to Cut a Stick](https://leetcode.com/problems/minimum-cost-to-cut-a-stick/) — identify the cost shared by every choice of split.
- [ ] [Optimal Binary Search Tree](https://www.geeksforgeeks.org/problems/optimal-binary-search-tree2214/1) — closest match. Extend it to print the tree.
- [ ] [312 · Burst Balloons](https://leetcode.com/problems/burst-balloons/) — choose the last operation to make the two sides independent.

Read [USACO Guide on range DP](https://usaco.guide/gold/dp-ranges) and the [Optimal BST walkthrough](https://www.geeksforgeeks.org/dsa/optimal-binary-search-tree-dp-24/).

## 3. API design — Employee hierarchy

**Reported prompt** · Implement the following API. At least two operations must run in O(1). The author spent too much time on classes and interfaces and missed the complexity target.

| API | Implementation with employee → manager |
| --- | --- |
| `get(employee)` | Look up the direct manager |
| `addEmployee(manager, employee)` | Validate the manager and reject duplicate employees before insertion |
| `changeManager(employee, oldManager, newManager)` | Verify the current manager matches oldManager, then replace it |

### Is one HashMap enough?

A commenter raised this question. **Yes, for the stated lookup direction.** In Java, use a `HashMap<EmployeeId, ManagerId>` with a reserved root marker. If the inputs guarantee a valid hierarchy, all three operations take expected O(1) time, with O(n) storage.

If cycle prevention is required, walk upward from the proposed manager. Reject the change if you encounter the employee. This costs O(height) while get and add still meet the target. Adding a fresh employee under an existing manager cannot create a cycle.

> [!example] Test the contract
> With A managing B and B managing C, moving B under C creates a cycle. Moving C under A is valid. Retrying that move with B as the old manager should fail because the request is stale.

**Possible extensions** · To enumerate direct reports, maintain a second map from manager to a set of employees. Traverse those sets for indirect reports. Under concurrent updates, protect validation and both index updates together. Clarify root handling, missing IDs and manager deletion before coding.

### Practice

- [ ] Implement the three methods above and test stale updates, self-reporting, cycles and missing employees.
- [ ] [690 · Employee Importance](https://leetcode.com/problems/employee-importance/) — traverse a reporting hierarchy.
- [ ] [380 · Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/) — maintain two structures under a time constraint.
- [ ] [1396 · Design Underground System](https://leetcode.com/problems/design-underground-system/) — choose indexes from API access patterns.

## 4. High-level design — Single-node cache

**Reported prompt** · Design an in-memory key-value cache on one machine. The discussion covered LRU, TTL, concurrent access, read/write performance and write-ahead logging (WAL). The author kept returning to CAP despite the single-machine scope. A distributed extension appeared as speculation in the comments.

### Start with the contract

Ask about capacity in entries or bytes, expiration semantics, read/write mix, acceptable latency and whether acknowledged writes must survive a crash. Sketch `get(key)`, `put(key, value, ttl)` and `delete(key)`.

| Concern | Design and trade-off |
| --- | --- |
| Lookup | A hash map points to nodes containing key, value and expiry time. |
| Capacity | A doubly linked list orders nodes by recency. Move hits to the front and evict from the tail in O(1). Account for metadata if memory is limited by bytes. |
| Expiration | Check expiry on every read. A background sweep or min-heap reclaims expired entries that nobody reads. Ignore stale expiry events after a refresh. |
| Concurrency | Begin with one lock protecting the map and list. Measure contention before splitting locks. Per-shard lists reduce contention but give up exact global LRU. |
| Throughput | Benchmark read-heavy, write-heavy and hot-key workloads. Measure hit rate, tail latency, lock wait and memory use. |

> [!question] Can every GET take a shared read lock?
> An exact LRU hit moves a node. Two concurrent readers can corrupt the links even if the map itself is thread-safe. Protect the recency update or buffer access events and accept approximate ordering.

### Walk through recovery

If the cache can be rebuilt from a source of truth, clarify whether persistence is needed. If durable writes are required, describe the following sequence.

1. Append the mutation to a WAL. For durable acknowledgments, flush the record to stable storage before acknowledging success.
2. Apply mutations in log order. Store absolute expiration times so a restart cannot extend TTL.
3. Periodically save a consistent snapshot with its log position. Retire covered log records only once the snapshot is durable.
4. Restore the latest snapshot, replay subsequent complete records and discard expired entries. Test a crash during a write.

### Practice

- [ ] [146 · LRU Cache](https://leetcode.com/problems/lru-cache/) — implement the map and linked list.
- [ ] [2622 · Cache With Time Limit](https://leetcode.com/problems/cache-with-time-limit/) — study TTL refresh behavior. This exercise uses JavaScript. Recreate the behavior in Java with a controllable clock.
- [ ] [460 · LFU Cache](https://leetcode.com/problems/lfu-cache/) — compare frequency and recency policies.
- [ ] Build a Java cache with capacity, TTL and thread-safe operations. Test simultaneous hits, refresh before expiry and recovery after restart.

**Vault** · [[Upskill/SysDes/LLD/LRU and LFU Cache|LRU and LFU Cache]] · [[Upskill/ProgramLang/Java/Concurrency|Java Concurrency]]  
**Read** · [Caffeine design](https://github.com/ben-manes/caffeine/wiki/Design) · [Redis eviction](https://redis.io/docs/latest/develop/reference/eviction/) · [Redis persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) · [Write-ahead log](https://martinfowler.com/articles/patterns-of-distributed-systems/write-ahead-log.html)

## Before the mock interview

- [ ] Explain why a successful union reduces the island count exactly once.
- [ ] Derive the interval sum aloud and reconstruct one optimal BST.
- [ ] State each API’s complexity before writing classes.
- [ ] Trace a cache hit, an eviction, an expiry and a restart on one machine.
- [ ] Say which assumptions drive each decision and what requirement would change it.
