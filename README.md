# ⚙️ Smart Control Optimization Project

## 📌 Project Overview

This project investigates the performance of different optimization algorithms in tuning intelligent and conventional controllers for second-order, third-order, and fourth-order control systems.

The main objective is to compare optimization algorithms and controller architectures and identify combinations that achieve strong control performance while considering computational execution time.

The project combines classical control theory, neural networks, fuzzy logic, genetic programming, and numerical optimization.

## 🎯 Project Objectives

- Design and simulate second-order, third-order, and fourth-order control systems.
- Implement conventional and intelligent controllers.
- Apply optimization algorithms to tune controller parameters.
- Evaluate and compare controller performance.
- Analyze system stability and closed-loop step responses.
- Compare optimization quality and computational efficiency.

## 🧠 Controllers

### 1. PID Controller
A conventional Proportional-Integral-Derivative controller used to improve tracking performance and reduce control error.

### 2. Neural Network Controller
A neural-network controller with a 3-5-1 architecture:
- 3 inputs: error, integral, and derivative.
- 5 hidden neurons.
- 1 output: control signal.
- 26 optimizable weights and biases.

### 3. Fuzzy Logic Controller
A hybrid Mamdani Fuzzy PD controller with integral action. The implementation uses:
- Error and derivative inputs.
- Three membership functions: Negative Big (NB), Zero (ZE), and Positive Big (PB).
- Nine IF-THEN fuzzy rules.
- Minimum AND operator and maximum aggregation.
- Centroid defuzzification.
- Four optimizable parameters: Kp, Kd, Ku, and Ki.

### 4. Genetic Programming Controller
A controller represented using mathematical expression trees. It uses:
- Addition, subtraction, multiplication, and division.
- Error, integral, derivative, and numerical constants as terminals.
- Recursive expression-tree evaluation.
- Protected division.
- Control-signal saturation.

## 🚀 Optimization Algorithms

| Algorithm | Description |
|---|---|
| Genetic Algorithm (GA) | Evolutionary optimization inspired by natural selection. |
| Differential Evolution (DE) | Population-based optimization using vector differences. |
| Particle Swarm Optimization (PSO) | Optimization inspired by collective swarm behavior. |
| Simulated Annealing (SA) | Probabilistic optimization inspired by physical annealing. |
| Genetic Programming (GP) | Evolution of mathematical expressions and controller structures. |

GA, DE, PSO, and SA are used for numerical controller-parameter tuning. Genetic Programming is also evaluated separately for evolving controller structures.

## ⚙️ Control System Models

The experiments investigate:
- Second-order systems.
- Third-order systems.
- Fourth-order systems.

System stability is checked through pole analysis, and open-loop and closed-loop step responses are evaluated.

## 📊 Performance Evaluation

Controller performance is evaluated using:

- **Rise Time:** Time required for the response to reach its target range.
- **Settling Time:** Time required for the response to settle within the specified tolerance.
- **Overshoot:** Amount by which the response exceeds the reference value.
- **Steady-State Error:** Difference between the reference and final output.
- **Integral Absolute Error (IAE):** Integral of the absolute tracking error.

A weighted objective function combines performance metrics for optimization and comparison.

## 🧪 Experimental Setup

The notebook includes:
- 3 plant models.
- 4 controller architectures.
- 4 numerical optimization algorithms.
- 48 numerical optimization experiments.
- Additional Genetic Programming Evolution experiments on the three plants.

Results are compared using tables, step-response plots, and optimization convergence plots.

## 🏆 Key Findings

According to the experiments and conclusions recorded in the notebook:

1. PSO achieved the best average objective value among the four numerical optimization algorithms.
2. PID optimized using PSO achieved the best overall result for the second-order plant.
3. The best controller-optimizer combination depended on the plant order.
4. For the fourth-order plant, the Fuzzy controller optimized using DE achieved the best result.
5. The GP controller with optimized numerical constants achieved the lowest average objective among the evaluated controller types.
6. Genetic Programming Evolution generated different controller expressions, but its current results did not outperform the numerical optimization experiments.

## 🛠️ Technologies & Libraries

- Python
- NumPy
- Matplotlib
- Python Control Systems Library
- Jupyter Notebook / Google Colab

## 🚀 Installation & Execution

### 1. Clone the Repository

```bash
git clone https://github.com/abdulrhman500-aed/Smart-Control-Optimization-Project.git
cd Smart-Control-Optimization-Project
```

### 2. Install Dependencies

```bash
pip install numpy matplotlib control notebook
```

### 3. Run the Notebook

```bash
jupyter notebook
```

Alternatively, upload the `.ipynb` notebook to Google Colab.

Run the notebook cells sequentially to define the plant models, implement controllers and optimization algorithms, execute experiments, calculate performance metrics, and visualize the results.

## ⚠️ Limitations

- Relatively small optimization iteration budgets.
- Different iteration budgets for some optimization algorithms.
- Limited number of plant models.
- Genetic Programming Evolution requires further parameter tuning.
- Additional testing is needed to evaluate robustness under noise and external disturbances.

## 🔮 Future Improvements

- Increase optimization iterations and population sizes.
- Improve Genetic Programming Evolution.
- Test additional control system models.
- Investigate robustness against noise and disturbances.
- Use unified computational budgets for fairer algorithm comparisons.
- Explore additional intelligent optimization techniques.

## 👨‍💻 Author

**Abdulrahman Abdelmoneim**

GitHub: [@abdulrhman500-aed](https://github.com/abdulrhman500-aed)

## 📄 License

No license has currently been specified for this project. Please contact the repository owner before reusing or redistributing its contents.
