# AI Search Algorithms & Constraint Satisfaction Problems (Assignment 2)

This repository contains implementations of classic Artificial Intelligence search strategies, robotic pathfinding algorithms, and Constraint Satisfaction Problems (CSP) for **Assignment 2**.

---

## 📂 Repository Structure

text
├── Distances.csv                  # Pairwise road distance matrix for 50 Indian cities
├── ts_districts.csv               # Bordering/adjacent district data for Telangana state
├── 1                              # Q1: Dijkstra's Algorithm (Uniform-Cost Search) on Indian cities
├── 2                              # Q2: UGV Battlefield 70x70 navigation with static obstacles
├── 3                              # Q3: Dynamic obstacle avoidance using online replanning
├── 4                              # Q4: Classic Romania & Indian Routes A* search
├── 5                              # Q5: Telangana Districts Map Coloring using CSP Backtracking
└── README.md                    # Project documentation
Programming assignment: 1. When actions have different costs in a state based search space, an obvious choice is to use best-first search where the evaluation function is the cost of the path from the root to the current node. This is called Dijkstra’s algorithm by the theoretical computer science community, and uniform-cost search Uniform-cost search by the AI community. Implement the Dijkstra’s algorithm to all the cities in India and their Road distances. This info may be taken from open sources.

2. An Unmanned Ground Vehicle (UGV) is a robot that finds the optimal path from a given userspecified start node to a user-specified Goal node on a map of a small area in a battlefield (Eg 70x70 Kms). There are obstacles known a-priori. The density of the obstacles can be generated randomly with three different levels of density. Design an algorithm that makes the UGV to navigate through this grid space avoiding all the known obstacles to reach the goal by the shortest distance. Trace this path along with the Measures of Effectiveness.

3. In the above problem, we relax the condition that all obstacles are Static. In a real world, obstacles can be dynamic and not known a priori. How do you make the UGV navigate and find the optinal path in a dynamic obstacles environment.

 4 .  Given the road map of Romania, find a path from Arad to Bucharest using a search algorithm. Arad is the initial state and Bucharest is the goal state. The cities connected by roads represent possible actions, and the objective is to find a valid route from Arad to Bucharest, preferably minimizing the total road distance. we have to implement it for indian routes. 
 
5      map coloring problem implement it for TS districts.  
