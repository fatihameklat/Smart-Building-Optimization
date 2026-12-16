# Smart Building Energy Optimization

## 1. Project Description

This project focuses on optimizing the energy consumption of a smart building while maintaining occupant comfort.

The main objective is to find the best hourly settings for heating, ventilation, and lighting over a 24-hour period.

To achieve this, we combine Machine Learning models with metaheuristic optimization algorithms.

## 2. Project Objectives

- Minimize daily energy consumption.
- Maintain occupant comfort.
- Predict building behavior using Artificial Intelligence.
- Compare Genetic Algorithm (GA) and Particle Swarm Optimization (PSO).
- Evaluate the performance of hybrid approaches.

## 3. Dataset

The project uses a Smart Building dataset containing sensor measurements collected every 5 minutes over 35 days.

- Number of original measurements: 10,080.
- Number of original features: 193.
- Period: 01/06/2023 to 05/07/2023.

Dataset source:

https://doi.org/10.5281/zenodo.10039896

## 4. Methodology

### 4.1 Data Preprocessing
- Data cleaning.
- Handling missing values.
- Removing constant columns.
- Hourly data aggregation.
- Feature selection.

### 4.2 Machine Learning: Random Forest

Five Random Forest regression models are used to predict:

- Heating power.
- Ventilation power.
- Temperature.
- CO2 concentration.
- Lighting level.

These models act as a building simulator for evaluating optimization solutions.

### 4.3 Metaheuristic Algorithms

**Genetic Algorithm (GA)**

Used to search for optimal building operating schedules through selection, crossover, mutation, and elitism.

**Particle Swarm Optimization (PSO)**

Used to optimize building operating schedules through particle movement and individual and global best positions.

### 4.4 Hybrid Approaches

Two hybrid approaches are implemented and compared:

- Random Forest + Genetic Algorithm.
- Random Forest + PSO.

An expert rule is also used to initialize the optimization algorithms.

## 5. Experimental Results

The best predicted energy savings were obtained using PSO initialized with an expert rule.

| Method | Predicted Energy Savings |
|---|---:|
| Genetic Algorithm + RF | 36.4% |
| PSO + RF | 36.8% |
| Genetic Algorithm + Expert Rule | 48.7% |
| PSO + Expert Rule | 50.0% |

**Note:** These savings are model predictions and have not been measured in a real building.

## 6. Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- SciPy
- Jupyter Notebook

## 7. Project Structure

```text
Smart-Building-Optimization/
│
├── notebook/
│   └── Projet_Smart_Building.ipynb
│
├── rapport/
│   └── Rapport_Smart_Building.pdf
│
├── README.md
└── requirements.txt
```

## 8. Installation and Execution

Clone the repository:

```bash
git clone https://github.com/fatihameklat/Smart-Building-Optimization.git
```

Go to the project directory:

```bash
cd Smart-Building-Optimization
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebook in the `notebook` folder and run the cells.

## 9. Project Team

- MEKLAT Fatiha
- TIGHILT Fatima

**Master 2 – Artificial Intelligence**

Université Abderrahmane Mira – Béjaïa

Academic Year: 2026–2027
