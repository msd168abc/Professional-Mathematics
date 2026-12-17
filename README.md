# Professional Mathematics (专业数学)

> **An Innovative Data-Science-Driven Mathematics Curriculum for Higher Vocational Education**  
> Bringing math to life through real-world Python & Jupyter Notebook projects—making abstract concepts visual, interactive, and practical.

---

## 📚 Overview

This repository serves as a hands-on companion to the textbook *Fundamentals of Higher Mathematics* (*《高等数学基础》*, by Xie Jiuxia, Southeast University Press). By integrating **Python** and **Jupyter Notebook** into traditional math instruction, this project establishes a closed-loop learning workflow: **Theory → Practice → Application**.

### Key Highlights
* **Tool-Driven**: Implements core mathematical concepts using mainstream scientific computing libraries (`numpy`, `matplotlib`, `sympy`, `scipy`, `scikit-learn`).
* **Scenario-Based**: Features 5 real-world industrial and business case studies covering resource allocation, curve fitting, periodic modeling, and market forecasting.
* **Visual Learning**: Every module includes intuitive visualizations—such as 3-set Venn diagrams, function plots, and shaded feasible regions with contour lines.
* **Progressive Structure**: Follows a step-by-step path from foundational exercises to comprehensive capstone projects, suitable for learners at different levels.

---

## 📂 Repository Structure

```text
Professional-Mathematics/
├── 专业数学 - 集合.ipynb        # Set Theory Basics (union, intersection, difference, deduplication)
├── 专业数学 - 函数.ipynb        # Function Basics (plotting, derivatives, extrema, inverse & composite functions)
├── 专业数学 - 不等式.ipynb      # Inequalities (absolute value, quadratic, linear systems + visualization)
└── 专业数学 - 项目式学习.ipynb  # ⭐ Capstone Projects (5 comprehensive real-world case studies)
```

---

## 🚀 5 Real-World Projects

All 5 projects are implemented in [专业数学 - 项目式学习.ipynb](./专业数学%20-%20项目式学习.ipynb).

### 1️⃣ Grade Analysis & Set Operations
* **Scenario**: Analyzing student pass/fail distributions across three subjects (Math, English, and Chinese).
* **Core Techniques**: Set intersection, union, difference, and complement + 3-set Venn diagram (`matplotlib_venn`).
* **Deliverables**: Automated student grouping (passed all three, at least one, any two subjects, or failed all) with annotated Venn diagram visualization.
* **📎 Prerequisite**: [专业数学 - 集合.ipynb](./专业数学%20-%20集合.ipynb)

---

### 2️⃣ Linear Programming — Optimal Resource Allocation
* **Scenario**: A factory manufactures Products A and B under machine-hour and labor-hour constraints, aiming to maximize total daily profit.
* **Core Techniques**: Linear constraint plotting + feasible region shading (`ConvexHull`) + objective function contour lines + integer solution enumeration.
* **Deliverables**: Shaded feasible region plot with all integer lattice points, optimal production plan $(40, 20)$, and maximum profit ($Z = 2200$).
* **📎 Prerequisite**: [专业数学 - 不等式.ipynb](./专业数学%20-%20不等式.ipynb)

**Mathematical Model**:
* **Constraints**:

$$
\begin{aligned}
& 2x + y \leq 100 && \text{(Machine hours)} \\
& x + 2y \leq 80 && \text{(Labor hours)} \\
& x \geq 0; y \geq 0 && \text{(Non-negativity)}
\end{aligned}
$$

* **Objective Function**:

$$
max Z = 40x + 30y \quad \text{(Maximize total profit)}
$$

---

### 3️⃣ Exponential Decay Fitting — Battery Capacity Prediction
* **Scenario**: Modeling the relationship between usage duration and remaining battery capacity.
* **Core Techniques**: Nonlinear exponential curve fitting (`scipy.optimize.curve_fit`) + $R^2$ goodness-of-fit evaluation + extrapolation.
* **Deliverables**: Fitted decay equation, physical interpretation of parameters (initial capacity, decay rate, standard error), and a 10–20 hour forecast curve with a 20% usability threshold.
* **📎 Prerequisite**: [专业数学 - 函数.ipynb](./专业数学%20-%20函数.ipynb)

**Fitted Model**:

$$
y = 99.77 \times e^{-0.099x}
$$

* **Key Code Snippet**:
  ```python
  def exp_func(x, a, b):
      return a * np.exp(b * x)

  # Curve fitting and R² evaluation
  params, cov = curve_fit(exp_func, x_data, y_data)
  r2 = r2_score(y_data, exp_func(x_data, *params))
  ```

---

### 4️⃣ Trigonometric Modeling — Daylight Duration Forecasting
* **Scenario**: Simulating and forecasting the annual periodic variation of daylight hours in a specific region.
* **Core Techniques**: Cosine curve fitting $A \cdot \cos(Bx + C) + D$ + multi-month cross-year forecasting.
* **Deliverables**: Physical interpretation of fitted parameters and a 12-month future daylight forecast plot.
* **📎 Prerequisite**: [专业数学 - 函数.ipynb](./专业数学%20-%20函数.ipynb)

**Fitted Model**:

$$
y = -2.63 \times \cos(0.91x + 0.76) + 11.75
$$

> **Parameter Interpretation**:
> * $A$: Amplitude (range of daylight variation)
> * $B$: Frequency / period factor
> * $C$: Phase shift (determines the month of peak daylight)
> * $D$: Vertical shift (average daylight duration)

---

### 5️⃣ Composite Model Fitting — Smartphone Market Forecasting
* **Scenario**: Forecasting long-term global smartphone sales trends (2025–2040) based on historical data (1980–2024).
* **Core Techniques**: Horizontal comparison of 8 mathematical models + Mean Squared Error (MSE) evaluation + 15-year extrapolation.
* **📎 Prerequisite**: [专业数学 - 函数.ipynb](./专业数学%20-%20函数.ipynb)

**Sample Candidate Models**:
* **Single Exponential Model**:

$$
y = a \times e^{bx}
$$

* **Double Exponential + Power Composite Model**:

$$
y = a \times e^{bx} + c \times e^{dx} + e \times x^f
$$

* **Double Exponential + Logarithmic Composite Model**:

$$
y = a \times e^{bx} + c \times e^{dx} + e \times \ln(x)
$$

---

## 🛠️ Environment Setup

### Install Dependencies
```bash
pip install numpy matplotlib sympy scipy scikit-learn pulp matplotlib_venn
```

### How to Run
* **Run Locally**:
  ```bash
  jupyter notebook "专业数学 - 项目式学习.ipynb"
  ```
* **Run Online (Recommended)**:
  Upload the `.ipynb` files directly to **Google Colab**, **Kaggle**, or **Binder** for zero-setup execution in the browser.

---

## 📖 Learning Path & Teaching Guide

### 🔰 For Beginners
1. Work through the foundational notebooks in order: **Sets → Functions → Inequalities**.
2. Focus on connecting each code cell to its underlying mathematical principle.
3. Experiment by modifying parameters and observing real-time changes in the plots.

### 🎯 For Advanced Learners
1. Jump directly into `专业数学 - 项目式学习.ipynb`.
2. Modify boundary conditions (e.g., battery decay rates, factory resource limits).
3. Replace the sample data with real-world datasets for independent modeling.

### 💡 For Instructors
* **Flipped Classroom**: Assign notebooks as pre-class exploration tasks, freeing up class time for scenario analysis and extensions.
* **Blended Learning**: Pair directly with textbook chapters in a three-stage workflow: *Concept Lecture → Live Code Demo → Project Practice*.

---

## 🎓 Pedagogical Advantages

| Topic | Traditional Approach | This Project's Approach |
| :--- | :--- | :--- |
| **Set Operations** | Abstract definitions with hand-drawn 2-set Venn diagrams | Automated, accurate 3-set Venn diagrams generated in Python |
| **Inequalities** | Tedious manual algebra and rough number-line sketches | Symbolic solving with `SymPy` and precise graphical shading |
| **Curve Fitting** | Heavy formula derivation, limited to idealized data | Multi-model comparison on realistic data with $R^2$ / MSE metrics |
| **Linear Programming** | Restricted to simple 2D graphical methods | Automated feasible region shading with full integer solution enumeration |

### Core Competencies Developed
* **Mathematical Modeling**: Translating practical business/engineering problems into mathematical formulations.
* **Scientific Computing**: Applying Python's data science ecosystem to solve mathematical problems efficiently.
* **Data Analysis**: Mastering curve fitting, extrapolation, and quantitative model evaluation.
* **Data Visualization**: Communicating analytical conclusions clearly through publication-ready charts.

---

## 🤝 Contributing

Contributions from educators and developers are warmly welcome! Feel free to open an issue or submit a pull request with new teaching cases, datasets, or improvements.

## 📄 License

This project is open-sourced for educational purposes. Feel free to use and adapt it with attribution.
