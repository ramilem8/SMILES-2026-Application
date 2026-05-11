# SMILES 2026 Application Project Solution

**Applicant:** Ramilə Mirzə  
**Institution:** Azerbaijan University of Architecture and Construction

## Section 1: Graphical Models and SVM Theory

### Q1. Directed Graphical Model Analysis
In the v-structure $A \rightarrow B \leftarrow C$:
* **Observation:** $A$ and $C$ are marginally independent. However, conditioning on the collider $B$ (or its descendants) "opens" the path, making $A$ and $C$ dependent.
* **Result:** $A$ and $C$ are independent, but become dependent when conditioning on $B$.

### Q2. SVM Geometric Margin
In a hard-margin linear SVM with the hyperplane $w^T x + b = 0$:
* The distance from the hyperplane to the nearest support vector (where $|w^T x + b| = 1$) is defined as the geometric margin $\rho$.
* **Formula:** $\rho = \frac{1}{\|w\|}$.

---

## Section 2: Decision Trees and Bayesian Priors

### Q3. Pruning in Decision Trees
* **Definition:** Pruning is the process of removing branches that have weak predictive power. 
* **Goal:** To reduce model complexity and prevent overfitting, thereby improving generalization on unseen data.

### Q4. Conjugate Priors
* **Finding:** The conjugate prior for a **Bernoulli** likelihood is the **Beta** distribution. 
* **Reasoning:** The posterior distribution remains in the same probability distribution family as the prior.

---

## Section 3: Deep Learning and Optimization

### Q5. MAP Estimation in Linear Regression
* **Likelihood:** Gaussian noise leads to the Sum of Squared Errors (SSE).
* **Prior:** A zero-mean Gaussian prior on weights $w$ corresponds to $L_2$ regularization.
* **Objective:** Minimizing **Sum of squared errors + lambda * ||w||_2^2**.

### Q6. CNN Parameter Calculation
For the specified architecture (32x32x3 RGB input):

1. **Conv Layer 1 (16 filters, 3x3):** $((3 \times 3 \times 3) + 1) \times 16 = 448$
2. **Conv Layer 2 (32 filters, 3x3):** $((3 \times 3 \times 16) + 1) \times 32 = 4,640$
3. **Global Average Pooling:** 0 parameters.
4. **FC Layer 1 (32 to 64):** $(32 + 1) \times 64 = 2,112$
5. **FC Layer 2 (64 to 32):** $(64 + 1) \times 32 = 2,080$
6. **FC Layer 3 (32 to 10):** $(32 + 1) \times 10 = 330$

**Total Trainable Parameters:** **9,610**