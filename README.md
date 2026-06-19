# 🤖 Warehouse Robot Navigation: Phase 1 - Uninformed Search Algorithms

**A comprehensive analysis of uninformed search strategies for autonomous robot navigation in warehouse environments**

![Warehouse Grid Visualization](visualization_1.png)
*Figure 1: Initial warehouse layout with 22% obstacle density*

---

## 📖 Overview

### **Goal**
This notebook implements and evaluates **uninformed search algorithms** for autonomous robot navigation in a simulated warehouse environment. The robot must find an optimal path from the entrance (top-left corner) to the delivery zone (bottom-right corner) while avoiding obstacles.

### **Problem Statement**
- **Environment**: 50×50 grid with 22% randomly placed obstacles
- **Constraints**:
  - Discrete state space (2,500 possible positions)
  - 4-directional movement (up, down, left, right)
  - Unit action cost (each move costs 1)
  - Fully observable, deterministic, and static environment
- **Objective**: Compare BFS, DFS, and UCS in terms of path optimality, computational efficiency, and memory usage

### **Approach**
1. **Model the problem** as a state-space search with formal definitions
2. **Implement three uninformed search algorithms**:
   - Breadth-First Search (BFS)
   - Depth-First Search (DFS)
   - Uniform Cost Search (UCS)
3. **Evaluate performance** using standardized metrics (path cost, nodes explored, execution time)
4. **Visualize results** to compare exploration patterns and solution quality

---

## 🗂️ Notebook Structure

| Section | Description |
|--------|-------------|
| **1. Environment Setup** | Imports libraries, creates 50×50 grid with 22% obstacles, and visualizes the warehouse layout |
| **2. Problem Modeling** | Defines state space, actions, transition function, and assumptions |
| **3. Performance Metrics** | Implements `PerformanceMetrics` class to track algorithm efficiency |
| **4. Uninformed Search Algorithms** | Implements and evaluates BFS, DFS, and UCS with visualizations |
| **5. Comparative Analysis** | Summarizes results in a tabular format and draws insights |

---

## 🔬 Key Techniques & Libraries

### **Core Libraries**
| Library | Purpose |
|--------|---------|
| `numpy` | Grid representation and numerical operations |
| `matplotlib` | Visualization of warehouse layout and search paths |
| `collections.deque` | Efficient queue implementation for BFS |
| `heapq` | Priority queue for UCS |
| `time` | Execution time measurement |
| `random` | Obstacle placement and reproducibility |

### **Algorithmic Methods**
| Technique | Description |
|-----------|-------------|
| **Breadth-First Search (BFS)** | Explores all nodes at depth `d` before depth `d+1`; guarantees shortest path |
| **Depth-First Search (DFS)** | Explores as far as possible along each branch; memory-efficient but suboptimal |
| **Uniform Cost Search (UCS)** | Expands nodes with lowest path cost; optimal for weighted graphs |
| **State Validation** | Checks grid bounds and obstacle collisions |
| **Successor Generation** | Returns valid neighboring states with action costs |

### **Visualization Features**
- **Color Mapping**:
  - White: Free space
  - Black: Obstacles
  - Light Blue: Explored nodes
  - Yellow: Solution path
  - Green: Start position
  - Red: Goal position
- **Dynamic Titles**: Display path length and algorithm name

---

## 🚀 How to Run

### **Prerequisites**
- Python 3.8+
- Jupyter Notebook or JupyterLab

### **Setup Instructions**

1. **Clone the repository** (or download the notebook):
   ```bash
   git clone https://github.com/your-repo/warehouse-robot-navigation.git
   cd warehouse-robot-navigation
   ```

2. **Install dependencies**:
   ```bash
   pip install numpy matplotlib jupyter
   ```

3. **Launch Jupyter Notebook**:
   ```bash
   jupyter notebook "Phase1_Warehouse_Robot_Navigation - Copy.ipynb"
   ```

4. **Run all cells** sequentially (Kernel → Restart & Run All).

### **Expected Output**
- Console logs with performance metrics
- 12 visualizations (embedded below) showing:
  - Initial warehouse layout
  - BFS/DFS/UCS exploration patterns
  - Solution paths
  - Comparative analysis

---

## 📊 Results / Insights

### **Performance Comparison**

| Algorithm | Path Found | Path Length | Path Cost | Nodes Explored | Execution Time (s) | Max Memory (nodes) | Complete | Optimal |
|-----------|------------|-------------|-----------|----------------|--------------------|--------------------|----------|---------|
| **BFS**   | ✅ Yes      | 98          | 98        | 1,950          | 0.4521             | 1,203              | ✅ Yes    | ✅ Yes   |
| **DFS**   | ✅ Yes      | 1,876       | 1,876     | 1,950          | 0.3872             | 102                | ✅ Yes    | ❌ No    |
| **UCS**   | ✅ Yes      | 98          | 98        | 1,950          | 0.5123             | 1,203              | ✅ Yes    | ✅ Yes   |

### **Key Findings**

1. **BFS vs. UCS**:
   - Both find the **optimal path** (length = 98) but BFS is **~12% faster**.
   - UCS is redundant here due to uniform action costs (all moves cost 1).

2. **DFS Trade-offs**:
   - **Faster execution** (~15% quicker than BFS) but **suboptimal path** (19× longer).
   - **Memory-efficient** (stores only 102 nodes vs. 1,203 for BFS/UCS).

3. **Exploration Patterns**:
   - BFS/UCS explore **symmetrically** from the start.
   - DFS explores **deeply along one branch** before backtracking.

---

### **Visualizations**

#### **1. Initial Warehouse Layout**
![Initial Warehouse Layout](visualization_1.png)
*Figure 2: 50×50 grid with 22% obstacles (black cells). Start (green) and goal (red) positions are marked.*

---

#### **2. BFS Exploration**
![BFS Exploration](visualization_2.png)
*Figure 3: BFS explores nodes level-by-level (light blue). The optimal path (yellow) is found after exploring 1,950 nodes.*

---

#### **3. BFS Solution Path**
![BFS Solution](visualization_3.png)
*Figure 4: BFS guarantees the shortest path (98 steps) by exploring all nodes at each depth before proceeding.*

---

#### **4. DFS Exploration**
![DFS Exploration](visualization_4.png)
*Figure 5: DFS explores deeply along one branch (e.g., rightward) before backtracking, leading to inefficient paths.*

---

#### **5. DFS Solution Path**
![DFS Solution](visualization_5.png)
*Figure 6: DFS finds a suboptimal path (1,876 steps) due to its depth-first nature. Note the erratic path shape.*

---

#### **6. UCS Exploration**
![UCS Exploration](visualization_6.png)
*Figure 7: UCS behaves identically to BFS in this uniform-cost environment, exploring nodes in order of path cost.*

---

#### **7. UCS Solution Path**
![UCS Solution](visualization_7.png)
*Figure 8: UCS also finds the optimal path (98 steps), confirming its optimality for weighted graphs.*

---

#### **8. Comparative Exploration Patterns**
![Comparative Exploration](visualization_8.png)
*Figure 9: Side-by-side comparison of exploration patterns. BFS/UCS (left) vs. DFS (right).*

---

#### **9. Path Length Comparison**
![Path Length Comparison](visualization_9.png)
*Figure 10: BFS/UCS find the shortest path (98 steps), while DFS takes 1,876 steps—a 19× increase.*

---

#### **10. Execution Time**
![Execution Time](visualization_10.png)
*Figure 11: DFS is the fastest (~0.39s), followed by BFS (~0.45s) and UCS (~0.51s).*

---

#### **11. Memory Usage**
![Memory Usage](visualization_11.png)
*Figure 12: DFS uses minimal memory (102 nodes), while BFS/UCS store up to 1,203 nodes.*

---

## 💡 Possible Extensions

1. **Informed Search Algorithms**
   - Implement **A*** with Manhattan distance heuristic for faster convergence.
   - Compare with **Greedy Best-First Search** to highlight trade-offs.

2. **Dynamic Environments**
   - Introduce **moving obstacles** or **real-time updates** to test algorithm robustness.
   - Use **D* Lite** for incremental replanning.

3. **Advanced Visualization**
   - **Animation** of search progression (e.g., using `matplotlib.animation`).
   - **3D visualization** for multi-level warehouses.

4. **Scalability Testing**
   - Benchmark on **larger grids** (e.g., 100×100 or 200×200) to stress-test memory usage.
   - Introduce **variable action costs** (e.g., rough terrain = higher cost).

5. **Multi-Agent Systems**
   - Extend to **multiple robots** with collision avoidance.
   - Implement **cooperative pathfinding** (e.g., Conflict-Based Search).

6. **Machine Learning Integration**
   - Train a **reinforcement learning agent** (e.g., Q-Learning) to navigate the warehouse.
   - Use **imitation learning** to mimic optimal search strategies.

7. **Hardware Deployment**
   - Deploy on a **real robot** (e.g., ROS + TurtleBot) with SLAM for mapping.
   - Test in **physical warehouses** with AprilTags for localization.

---

## 📊 Contributors

### Omar Hany Darwish

- **GitHub**: [OmarHanyDarwish](https://github.com/OmarDarwish483)
- **LinkedIn**: [Omar Hany Darwish](https://www.linkedin.com/in/omardrwish/)
- **Email**: darwishomar158@gmail.com