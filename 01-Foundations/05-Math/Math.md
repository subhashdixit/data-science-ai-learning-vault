# Mathematics

*Last updated: 27 November 2026 · Simple explanations, editable processes and detailed topic notes.*

**Contents**

- [01 · Start here](#math-start)
- [02 · Follow one complete process](#math-worked-process)
- [03 · Mathematics for Data and AI](#math-mathematics-for-data-and-ai)
- [04 · Connect a calculation to a model choice](#practice-connect-a-calculation-to-a-model-choice)
- [05 · Linear Algebra](#linear-algebra)
    - [5.1 · Vectors](#vectors)
        - [5.1.1 · Vector Basics](#vector-basics)
        - [5.1.2 · Vector Operations](#vector-operations)
        - [5.1.3 · Dot Product](#dot-product)
        - [5.1.4 · Cross Product](#cross-product)
        - [5.1.5 · Vector Spaces](#vector-spaces)
    - [5.2 · Matrices](#matrices)
        - [5.2.1 · Matrix Basics](#matrix-basics)
        - [5.2.2 · Matrix Operations](#matrix-operations)
        - [5.2.3 · Matrix Multiplication](#matrix-multiplication)
        - [5.2.4 · Transpose and Inverse](#transpose-and-inverse)
        - [5.2.5 · Determinants](#determinants)
        - [5.2.6 · Special Matrices](#special-matrices)
    - [5.3 · Eigenvalues and Eigenvectors](#eigenvalues-and-eigenvectors)
    - [5.4 · Matrix Decompositions](#matrix-decompositions)
        - [5.4.1 · LU Decomposition](#lu-decomposition)
        - [5.4.2 · QR Decomposition](#qr-decomposition)
        - [5.4.3 · SVD Singular Value Decomposition](#svd-singular-value-decomposition)
        - [5.4.4 · Eigendecomposition](#eigendecomposition)
        - [5.4.5 · Cholesky Decomposition](#cholesky-decomposition)
    - [5.5 · Norms and Distances](#norms-and-distances)
- [06 · Calculus](#calculus)
    - [6.1 · Derivatives](#derivatives)
        - [6.1.1 · Single Variable](#single-variable)
        - [6.1.2 · Partial Derivatives](#partial-derivatives)
        - [6.1.3 · Chain Rule](#chain-rule)
        - [6.1.4 · Product and Quotient Rules](#product-and-quotient-rules)
        - [6.1.5 · Gradient Vector](#gradient-vector)
    - [6.2 · Integrals](#integrals)
    - [6.3 · Multivariable Calculus](#multivariable-calculus)
        - [6.3.1 · Gradients](#gradients)
        - [6.3.2 · Jacobians](#jacobians)
        - [6.3.3 · Hessians](#hessians)
        - [6.3.4 · Directional Derivatives](#directional-derivatives)
    - [6.4 · Optimization](#optimization)
        - [6.4.1 · Finding Extrema](#finding-extrema)
        - [6.4.2 · Lagrange Multipliers](#lagrange-multipliers)
        - [6.4.3 · Constrained Optimization](#constrained-optimization)
- [07 · Probability](#probability)
    - [7.1 · Probability Basics](#probability-basics)
        - [7.1.1 · Sample Spaces and Events](#sample-spaces-and-events)
        - [7.1.2 · Probability Rules](#probability-rules)
        - [7.1.3 · Conditional Probability](#conditional-probability)
        - [7.1.4 · Bayes Theorem](#bayes-theorem)
        - [7.1.5 · Independence](#independence)
    - [7.2 · Random Variables](#random-variables)
        - [7.2.1 · Discrete Random Variables](#discrete-random-variables)
        - [7.2.2 · Continuous Random Variables](#continuous-random-variables)
        - [7.2.3 · Expected Value](#expected-value)
        - [7.2.4 · Variance and Standard Deviation](#variance-and-standard-deviation)
        - [7.2.5 · Moments](#moments)
    - [7.3 · Probability Distributions](#probability-distributions)
        - [7.3.1 · Discrete Distributions](#discrete-distributions)
            - [7.3.1.1 · Bernoulli](#bernoulli)
            - [7.3.1.2 · Binomial](#binomial)
            - [7.3.1.3 · Poisson](#poisson)
            - [7.3.1.4 · Geometric](#geometric)
            - [7.3.1.5 · Negative Binomial](#negative-binomial)
        - [7.3.2 · Continuous Distributions](#continuous-distributions)
            - [7.3.2.1 · Uniform](#uniform)
            - [7.3.2.2 · Normal Gaussian](#normal-gaussian)
            - [7.3.2.3 · Exponential](#exponential)
            - [7.3.2.4 · Gamma and Beta](#gamma-and-beta)
            - [7.3.2.5 · Chi Squared](#chi-squared)
            - [7.3.2.6 · T Distribution](#t-distribution)
            - [7.3.2.7 · F Distribution](#f-distribution)
        - [7.3.3 · Multivariate Distributions](#multivariate-distributions)
    - [7.4 · Joint and Marginal Distributions](#joint-and-marginal-distributions)
    - [7.5 · Covariance and Correlation](#covariance-and-correlation)
    - [7.6 · Law of Large Numbers and CLT](#law-of-large-numbers-and-clt)
- [08 · Optimization Theory](#optimization-theory)
    - [8.1 · Gradient Descent](#gradient-descent)
        - [8.1.1 · Batch Gradient Descent](#batch-gradient-descent)
        - [8.1.2 · Stochastic Gradient Descent](#stochastic-gradient-descent)
        - [8.1.3 · Mini Batch Gradient Descent](#mini-batch-gradient-descent)
        - [8.1.4 · Learning Rate Strategies](#learning-rate-strategies)
    - [8.2 · Advanced Optimizers](#advanced-optimizers)
        - [8.2.1 · Momentum](#momentum)
        - [8.2.2 · AdaGrad](#adagrad)
        - [8.2.3 · RMSprop](#rmsprop)
        - [8.2.4 · Adam](#adam)
        - [8.2.5 · AdamW](#adamw)
    - [8.3 · Convex Optimization](#convex-optimization)
    - [8.4 · Non Convex Optimization](#non-convex-optimization)
- [09 · Additional Mathematical Foundations](#additional-mathematical-foundations)
    - [9.1 · Rank Conditioning and Numerical Stability](#rank-conditioning-and-numerical-stability)
    - [9.2 · Projections Orthogonality and Least Squares](#projections-orthogonality-and-least-squares)
    - [9.3 · Likelihood Log Likelihood MLE and MAP](#likelihood-log-likelihood-mle-and-map)
    - [9.4 · Entropy Cross Entropy and KL Divergence](#entropy-cross-entropy-and-kl-divergence)
    - [9.5 · Numerical Gradient Checking](#numerical-gradient-checking)
    - [9.6 · Monte Carlo Simulation and Rejection Sampling](#monte-carlo-simulation-and-rejection-sampling)
- [10 · Follow the gradient across one rental prediction](#practical-case)
- [11 · MATHEMATICS FOR MACHINE LEARNING](#math-mathematics-for-machine-learning)
- [12 · PROBABILITY & STATISTICS](#math-probability--statistics)
    - [12.1 · What You'll Learn](#math-what-youll-learn)
    - [12.2 · Recommended Order](#math-recommended-order)
    - [12.3 · Study Tips](#math-study-tips)
- [13 · WHAT YOU NEED FOR DIFFERENT ML ROLES](#math-what-you-need-for-different-ml-roles)
    - [13.1 · Entry Level Data Scientist](#math-entry-level-data-scientist)
    - [13.2 · ML Engineer](#math-ml-engineer)
    - [13.3 · Research / PhD Level](#math-research--phd-level)
    - [13.4 · Books](#math-books)
    - [13.5 · Online Courses](#math-online-courses)
    - [13.6 · Practice](#math-practice)
- [14 · The Language of Uncertainty](#math-the-language-of-uncertainty)
- [15 · PROBABILITY BASICS](#math-probability-basics)
    - [15.1 · Key Concepts](#math-key-concepts)
- [16 · BAYES' THEOREM](#math-bayes-theorem)
    - [16.1 · The Formula](#math-the-formula)
    - [16.2 · Visual Understanding](#math-visual-understanding)
- [17 · RANDOM VARIABLES](#math-random-variables)
    - [17.1 · Types](#math-types)
- [18 · PROBABILITY DISTRIBUTIONS](#math-probability-distributions)
    - [18.1 · Normal Distribution (Gaussian)](#math-normal-distribution-gaussian)
    - [18.2 · Binomial Distribution](#math-binomial-distribution)
    - [18.3 · Poisson Distribution](#math-poisson-distribution)
- [19 · EXPECTATION AND VARIANCE](#math-expectation-and-variance)
    - [19.1 · Expectation (Mean)](#math-expectation-mean)
    - [19.2 · Variance](#math-variance)
- [20 · CONDITIONAL PROBABILITY](#math-conditional-probability)
    - [20.1 · Independence](#math-independence)
- [21 · MAXIMUM LIKELIHOOD ESTIMATION](#math-maximum-likelihood-estimation)
- [22 · PROBABILITY IN ML - SUMMARY](#math-probability-in-ml---summary)
- [23 · LINEAR ALGEBRA - The Language of ML](#math-linear-algebra---the-language-of-ml)
- [24 · LINEAR ALGEBRA ROADMAP](#math-linear-algebra-roadmap)
- [25 · VECTORS](#math-vectors)
    - [25.1 · Visual Understanding](#math-visual-understanding-2)
    - [25.2 · Vectors in Machine Learning](#math-vectors-in-machine-learning)
    - [25.3 · Real-World Examples](#math-real-world-examples)
    - [25.4 · Vector Magnitude (Length)](#math-vector-magnitude-length)
    - [25.5 · Unit Vector (Normalization)](#math-unit-vector-normalization)
- [26 · MATRICES](#math-matrices)
    - [26.1 · Visual Understanding](#math-visual-understanding-3)
    - [26.2 · Matrix Representations](#math-matrix-representations)
    - [26.3 · Matrix Dimensions Matter](#math-matrix-dimensions-matter)
- [27 · VECTOR OPERATIONS](#math-vector-operations)
    - [27.1 · Vector Addition](#math-vector-addition)
    - [27.2 · Vector Subtraction](#math-vector-subtraction)
    - [27.3 · Scalar Multiplication](#math-scalar-multiplication)
- [28 · DOT PRODUCT](#math-dot-product)
    - [28.1 · What is Dot Product?](#math-what-is-dot-product)
    - [28.2 · Geometric Interpretation](#math-geometric-interpretation)
    - [28.3 · Visual Understanding](#math-visual-understanding-4)
    - [28.4 · Dot Product Applications](#math-dot-product-applications)
- [29 · MATRIX MULTIPLICATION](#math-matrix-multiplication)
    - [29.1 · Matrix Multiplication Rules](#math-matrix-multiplication-rules)
    - [29.2 · How It Works](#math-how-it-works)
    - [29.3 · Matrix Multiplication Visual](#math-matrix-multiplication-visual)
    - [29.4 · Neural Network Example](#math-neural-network-example)
- [30 · MATRIX INVERSE](#math-matrix-inverse)
    - [30.1 · Inverse Concept](#math-inverse-concept)
    - [30.2 · When Inverse Exists](#math-when-inverse-exists)
    - [30.3 · Solving Linear Equations](#math-solving-linear-equations)
    - [30.4 · ML Applications](#math-ml-applications)
- [31 · EIGENVALUES & EIGENVECTORS](#math-eigenvalues--eigenvectors)
    - [31.1 · What are Eigenvectors?](#math-what-are-eigenvectors)
    - [31.2 · Visual Interpretation](#math-visual-interpretation)
    - [31.3 · PCA Connection](#math-pca-connection)
    - [31.4 · Real-World Example](#math-real-world-example)
    - [31.5 · Applications](#math-applications)
- [32 · SVD (Singular Value Decomposition)](#math-svd-singular-value-decomposition)
    - [32.1 · What is SVD?](#math-what-is-svd)
    - [32.2 · SVD Visualization](#math-svd-visualization)
    - [32.3 · Truncated SVD](#math-truncated-svd)
    - [32.4 · Recommendation System Example](#math-recommendation-system-example)
    - [32.5 · SVD Applications](#math-svd-applications)
- [33 · How Neural Networks Learn](#math-how-neural-networks-learn)
- [34 · DERIVATIVES](#math-derivatives)
    - [34.1 · Visual Understanding](#math-visual-understanding-5)
- [35 · CHAIN RULE](#math-chain-rule)
    - [35.1 · The Rule](#math-the-rule)
- [36 · PARTIAL DERIVATIVES](#math-partial-derivatives)
    - [36.1 · Visual Understanding](#math-visual-understanding-6)
- [37 · GRADIENTS](#math-gradients)
    - [37.1 · Visual Understanding](#math-visual-understanding-7)
- [38 · GRADIENT DESCENT](#math-gradient-descent)
    - [38.1 · The Algorithm](#math-the-algorithm)
- [39 · BACKPROPAGATION](#math-backpropagation)
    - [39.1 · The Process](#math-the-process)
- [40 · OPTIMIZATION TECHNIQUES](#math-optimization-techniques)
    - [40.1 · Variants of Gradient Descent](#math-variants-of-gradient-descent)

<a id="math-start"></a>
## 01 · Start here

**Mathematics gives precise ways to represent data, measure change and reason under uncertainty.** Learn the meaning of a symbol before memorizing the formula.

| Area | Main question | Connection to data/AI |
|---|---|---|
| Linear algebra | How do values combine across dimensions? | Features, layers, projections and matrix factorization |
| Calculus | How does an output change when an input/parameter changes? | Gradients and optimization |
| Probability | What outcomes are possible and how likely are they? | Noise, predictions and conditional information |
| Optimization | Which allowed choice improves the objective? | Training and constrained decisions |
| Discrete mathematics | How do finite structures and logical rules work? | Sets, graphs, algorithms and proofs |
| Information theory | How uncertain or different are distributions? | Entropy, cross-entropy, KL divergence and coding |

A scalar is one number; a vector is an ordered collection; a matrix is a two-axis array. Shape, units and assumptions belong beside the equation. Equality of dimensions is necessary for a matrix operation, but does not prove that it is the intended operation.

Reference: [Mathematics for Machine Learning](https://mml-book.github.io/).


<a id="math-worked-process"></a>
## 02 · Follow one complete process

**Projection:** split a vector into the part along a direction and the remaining perpendicular part.

![Vector three two is projected onto the horizontal direction](../../images/curriculum/01-Foundations/05-Math/001-math-projection.png)

For vector x and nonzero direction u:

$$
\operatorname{proj}_u(x)=\frac{x^\top u}{u^\top u}u
$$

Here x = (3,2), u = (1,0), so the projection is (3,0) and the residual is (0,2). The transpose symbol **ᵀ** forms a dot product here. Projection supports least squares: separate fitted structure from residual error under the relevant geometry.

**Optimization:** let L(w) = (w − 2)², where w is one parameter and L is loss. Its derivative is 2(w − 2). With learning rate η = 0.25:

| Old w | Gradient | New w = old w − η × gradient |
|---:|---:|---:|
| 0 | −4 | 1 |
| 1 | −2 | 1.5 |
| 1.5 | −1 | 1.75 |

![Successive gradient updates approach the loss minimum](../../images/curriculum/01-Foundations/05-Math/002-math-gradient-steps.png)

The derivative is a local rate of change. A gradient contains partial derivatives for several parameters. A Hessian contains second derivatives/curvature. Convexity gives useful global-minimum properties under stated conditions; a generic neural objective need not be convex.

**Conditional probability:** in 1,000 dummy transactions, 10 are fraud. A detector finds 8 and falsely alerts on 99 legitimate cases. Of 107 alerts, only **8/107 ≈ 7.48%** are actual fraud.

![Base rates affect how many positive alerts are real events](../../images/curriculum/01-Foundations/05-Math/003-math-bayes-base-rate.png)

$$
P(F\mid A)=\frac{P(A\mid F)P(F)}{P(A)}
$$

**F** = fraud; **A** = alert; **P** = probability; the vertical bar means “given”. P(A given F) and P(F given A) answer different questions. Base rate and false positives matter.


<a id="math-mathematics-for-data-and-ai"></a>
## 03 · Mathematics for Data and AI

Linear algebra, calculus, probability, and optimization in one document.


<a id="practice-connect-a-calculation-to-a-model-choice"></a>
## 04 · Connect a calculation to a model choice

A derivative tells you which way the terrain slopes. Probability tells you how much uncertainty remains after measuring it.


**Represent** → **Measure** → **Optimize**

For squared loss (w − 3)² at w = 1, the derivative is −4. With a step size of 0.25, gradient descent moves to w = 2. A larger step can overshoot the minimum.


| Situation | What to try |
| --- | --- |
| Solve a stable least-squares model | Use linear algebra and check conditioning. |
| Compare uncertain outcomes | Use distributions and an explicit loss. |
| Debug training | Check step size, scales, and gradient magnitudes. |


<a id="linear-algebra"></a>
## 05 · Linear Algebra

**A linear map preserves addition and scalar multiplication.** Dot products measure alignment; norms measure size. Orthogonal directions have zero dot product. Rank counts independent directions; a rank-deficient design can have several coefficient solutions with the same fitted values. Eigenvectors are directions scaled by a square matrix. SVD factors a general matrix into orthogonal directions and singular values. Use a stable solve/least-squares routine instead of manually inverting a matrix.

Linear algebra translates many small calculations into operations on vectors and matrices. In regression, a row of features and a vector of learned weights combine into one prediction. The same notation exposes when shapes, units, or redundant features make a calculation unreliable.

**💙 The Language of Data**
Vectors and matrices represent many common ML calculations.

**What You'll Learn**


| Topic | Why It Matters | Link |
|-------|----------------|------|
| **Vectors** | Data points, features | [Learn](#vectors) |
| **Matrices** | Datasets, transformations | [Learn](#matrices) |
| **Dot Product** | Similarity, projections | [Learn](#dot-product) |
| **Matrix Multiplication** | Neural network operations | [Learn](#matrix-operations) |
| **Eigenvalues/Eigenvectors** | PCA, dimensionality reduction | [Learn](#eigenvalues-and-eigenvectors) |
| **Singular Value Decomposition** | Matrix factorization, compression | [Learn](#svd-singular-value-decomposition) |

**✅ Where You'll Use It**
- 🧠 **Neural Networks**: Matrix multiplications everywhere!
- 📊 **PCA**: Eigenvalues and eigenvectors
- 🖼️ **Computer Vision**: Image transformations
- 📝 **NLP**: Word embeddings are vectors
- 🎯 **Recommendation Systems**: Matrix factorization

**⭐ Quick Example**
```python
## Neural network layer = Matrix multiplication!
import numpy as np

## Input: 1 sample, 3 features
X = np.array([[1, 2, 3]])  # Shape: (1, 3)

## Weights: 3 inputs → 2 outputs
W = np.array([[0.1, 0.5],
              [0.2, 0.6],
              [0.3, 0.7]])  # Shape: (3, 2)

## Forward pass = Matrix multiplication
output = X @ W  # Shape: (1, 2)
## [[1.4, 2.6]]

## This is linear algebra in action!
```

**→ [Start Linear Algebra](#linear-algebra)**

---


<a id="vectors"></a>
### 5.1 · Vectors

A vector can represent quantities, a direction, or a coordinate tuple in a chosen basis. In a model, values in different positions can have different units, so geometry depends on scaling.


<a id="vector-basics"></a>
#### 5.1.1 · Vector Basics

![The vector (3, 4) has two components and Euclidean length 5. A feature vector orders values consistently, such as area followed by bedrooms. Reordering inputs without reordering fitted weights changes the prediction.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/005-vector-basics.png)

The vector (3, 4) has two components and Euclidean length 5. A feature vector orders values consistently, such as area followed by bedrooms. Reordering inputs without reordering fitted weights changes the prediction.


<a id="vector-operations"></a>
#### 5.1.2 · Vector Operations

![Add vectors of the same shape coordinate by coordinate and scale by multiplying every coordinate. For instance, (1, 2) + 2(3, 4) = (7, 10). Use weighted sums only after deciding what the coordinates and weights represent.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/006-vector-operations.png)

Add vectors of the same shape coordinate by coordinate and scale by multiplying every coordinate. For instance, (1, 2) + 2(3, 4) = (7, 10). Use weighted sums only after deciding what the coordinates and weights represent.


<a id="dot-product"></a>
#### 5.1.3 · Dot Product

![The dot product sums coordinate products. It gives projection information and underlies linear predictions. For (1, 2) and (3, 4), it is 11. Cosine similarity divides by both lengths and is undefined for a zero vector.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/007-dot-product.png)

The dot product sums coordinate products. It gives projection information and underlies linear predictions. For (1, 2) and (3, 4), it is 11. Cosine similarity divides by both lengths and is undefined for a zero vector.


<a id="cross-product"></a>
#### 5.1.4 · Cross Product

![In three dimensions the cross product yields a vector perpendicular to both inputs, with magnitude equal to the spanned parallelogram area. Swapping the input order flips its orientation. Use it for surface normals and rotation geometry.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/008-cross-product.png)

In three dimensions the cross product yields a vector perpendicular to both inputs, with magnitude equal to the spanned parallelogram area. Swapping the input order flips its orientation. Use it for surface normals and rotation geometry.


<a id="vector-spaces"></a>
#### 5.1.5 · Vector Spaces

![A vector space is closed under addition and scalar multiplication. A basis is a linearly independent spanning set. In a feature table, a redundant column can lie in the span of earlier columns and add no new linear direction.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/009-vector-spaces.png)

A vector space is closed under addition and scalar multiplication. A basis is a linearly independent spanning set. In a feature table, a redundant column can lie in the span of earlier columns and add no new linear direction.


<a id="matrices"></a>
### 5.2 · Matrices

A matrix can store a table or represent a linear map. For prediction, a design matrix has one row per example and one column per feature. Write the shape of every factor before multiplying.


<a id="matrix-basics"></a>
#### 5.2.1 · Matrix Basics

![An m-by-n matrix has m rows and n columns. Index by row and column and state which axis sums examples. In an n-by-d design matrix, a reduction over rows leaves d values.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/011-matrix-basics.png)

An m-by-n matrix has m rows and n columns. Index by row and column and state which axis sums examples. In an n-by-d design matrix, a reduction over rows leaves d values.


<a id="matrix-operations"></a>
#### 5.2.2 · Matrix Operations

![Addition requires matching shapes in ordinary linear algebra. Scalar multiplication changes all entries, and elementwise multiplication differs from matrix composition. Array libraries can broadcast operands, so assertions help distinguish a deliberate broadcast from a mistake.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/012-matrix-operations.png)

Addition requires matching shapes in ordinary linear algebra. Scalar multiplication changes all entries, and elementwise multiplication differs from matrix composition. Array libraries can broadcast operands, so assertions help distinguish a deliberate broadcast from a mistake.


<a id="matrix-multiplication"></a>
#### 5.2.3 · Matrix Multiplication

![If A has shape m × n and B has shape n × p, then AB has shape m × p. Each output entry is a row–column dot product. Matrix multiplication is associative under compatible dimensions and generally is not commutative.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/013-matrix-multiplication.png)

If A has shape m × n and B has shape n × p, then AB has shape m × p. Each output entry is a row–column dot product. Matrix multiplication is associative under compatible dimensions and generally is not commutative.

**Worked process — A matrix product collects many dot products**

![A matrix product collects many dot products. A=((1,2),(3,4)), B=((2,0),(1,2)). C11=1×2+2×1=4; C12=1×0+2×2=4; C21=3×2+4×1=10; C22=3×0+4×2=8. C=((4,4),(10,8)). Inner dimensions must match; output shape uses the two outer dimensions.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/097-matrix-multiplication-worked-calculation.png)

A=[[1,2],[3,4]], B=[[2,0],[1,2]].

For output C_ij, pair row i of A with column j of B and sum across their shared inner dimension.

C11=1×2+2×1=4; C12=1×0+2×2=4; C21=3×2+4×1=10; C22=3×0+4×2=8.

C=[[4,4],[10,8]]. Inner dimensions must match; output shape uses the two outer dimensions.

**When this helps.** Use this trace for neural layers, covariance operations, and linear-model batch predictions.

**Check before applying.** Elementwise multiplication and matrix multiplication have different contracts. Verify the shared axis and units.


<a id="transpose-and-inverse"></a>
#### 5.2.4 · Transpose and Inverse

![Transpose exchanges rows and columns. An inverse undoes a square nonsingular map. To solve Ax = b, use a factorization-based solver rather than materializing the inverse. For rectangular systems, use an appropriate least-squares or minimum-norm method.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/014-transpose-and-inverse.png)

Transpose exchanges rows and columns. An inverse undoes a square nonsingular map. To solve Ax = b, use a factorization-based solver rather than materializing the inverse. For rectangular systems, use an appropriate least-squares or minimum-norm method.


<a id="determinants"></a>
#### 5.2.5 · Determinants

![The signed determinant measures how a square map scales oriented volume. Zero implies the map collapses a direction. Use rank or singular values for numerical decisions, since a determinant can be small because of scaling.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/015-determinants.png)

The signed determinant measures how a square map scales oriented volume. Zero implies the map collapses a direction. Use rank or singular values for numerical decisions, since a determinant can be small because of scaling.


<a id="special-matrices"></a>
#### 5.2.6 · Special Matrices

![An identity leaves its operand unchanged, a diagonal matrix scales coordinate directions, and an orthogonal matrix preserves Euclidean length. Symmetric positive definite matrices arise from some covariance models and quadratic losses and admit efficient factorizations.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/016-special-matrices.png)

An identity leaves its operand unchanged, a diagonal matrix scales coordinate directions, and an orthogonal matrix preserves Euclidean length. Symmetric positive definite matrices arise from some covariance models and quadratic losses and admit efficient factorizations.


<a id="eigenvalues-and-eigenvectors"></a>
### 5.3 · Eigenvalues and Eigenvectors

![If Av = λv with v nonzero, the map scales that direction by λ. Symmetric covariance matrices have orthogonal eigendirections, which helps explain PCA. General matrices may have complex eigenvalues or too few independent eigenvectors for diagonalization.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/017-eigenvalues-and-eigenvectors.png)

If Av = λv with v nonzero, the map scales that direction by λ. Symmetric covariance matrices have orthogonal eigendirections, which helps explain PCA. General matrices may have complex eigenvalues or too few independent eigenvectors for diagonalization.

For the matrix diag(4, 1), multiplying [1, 0] returns [4, 0], so the direction stays horizontal and the eigenvalue is 4. A vector such as [1, 1] becomes [4, 1] and changes direction. For a covariance matrix, principal eigenvectors identify variance directions. If two eigenvalues are nearly equal, their individual directions can move substantially under small data changes.


<a id="matrix-decompositions"></a>
### 5.4 · Matrix Decompositions

Factorizations expose structure and let you solve systems or compute approximations efficiently. Choose according to shape and assumptions: LU for general square solves, QR for least squares, and SVD for rank or ill-conditioned rectangular problems.


<a id="lu-decomposition"></a>
#### 5.4.1 · LU Decomposition

![LU factors a square system into lower and upper triangular systems, usually with row pivoting for stability. Reuse the factors for several right-hand sides. For symmetric positive definite systems, Cholesky often costs less.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/019-lu-decomposition.png)

LU factors a square system into lower and upper triangular systems, usually with row pivoting for stability. Reuse the factors for several right-hand sides. For symmetric positive definite systems, Cholesky often costs less.


<a id="qr-decomposition"></a>
#### 5.4.2 · QR Decomposition

![QR expresses A as an orthogonal or orthonormal Q times triangular R. Least squares can use Qᵀb followed by a triangular solve. This avoids worsening conditioning by explicitly forming AᵀA.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/020-qr-decomposition.png)

QR expresses A as an orthogonal or orthonormal Q times triangular R. Least squares can use Qᵀb followed by a triangular solve. This avoids worsening conditioning by explicitly forming AᵀA.


<a id="svd-singular-value-decomposition"></a>
#### 5.4.3 · SVD Singular Value Decomposition

![SVD writes A = UΣVᵀ, with nonnegative singular values indicating the strength of each input-output direction. Keeping only the largest values yields the best fixed-rank approximation in common matrix norms. Truncation discards signal as well as noise when the spectrum has no clear gap.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/021-svd-singular-value-decomposition.png)

SVD writes A = UΣVᵀ, with nonnegative singular values indicating the strength of each input-output direction. Keeping only the largest values yields the best fixed-rank approximation in common matrix norms. Truncation discards signal as well as noise when the spectrum has no clear gap.


<a id="eigendecomposition"></a>
#### 5.4.4 · Eigendecomposition

![A diagonalizable map can be written A = VΛV⁻¹, so its action separates by eigenvector. For real symmetric A, choose orthonormal V and use Vᵀ instead of V⁻¹. Check the required assumptions before treating all square matrices this way.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/022-eigendecomposition.png)

A diagonalizable map can be written A = VΛV⁻¹, so its action separates by eigenvector. For real symmetric A, choose orthonormal V and use Vᵀ instead of V⁻¹. Check the required assumptions before treating all square matrices this way.


<a id="cholesky-decomposition"></a>
#### 5.4.5 · Cholesky Decomposition

![For a symmetric positive definite matrix, write A = LLᵀ with triangular L. This is useful for Gaussian covariance calculations and regularized linear solves. Failure can indicate nonpositive definiteness, redundant directions, or numerical precision problems.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/023-cholesky-decomposition.png)

For a symmetric positive definite matrix, write A = LLᵀ with triangular L. This is useful for Gaussian covariance calculations and regularized linear solves. Failure can indicate nonpositive definiteness, redundant directions, or numerical precision problems.


<a id="norms-and-distances"></a>
### 5.5 · Norms and Distances

![The L1 norm sums magnitudes, the L2 norm measures Euclidean length, and the infinity norm takes the largest magnitude. Choose a distance that matches real differences. An unscaled feature measured in thousands can dominate a Euclidean distance.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/024-norms-and-distances.png)

The L1 norm sums magnitudes, the L2 norm measures Euclidean length, and the infinity norm takes the largest magnitude. Choose a distance that matches real differences. An unscaled feature measured in thousands can dominate a Euclidean distance.


<a id="calculus"></a>
## 06 · Calculus

Calculus formalizes local change and accumulation. During learning, derivatives show how to adjust parameters, while integration turns a density into a probability. The local nature of a derivative matters when extrapolating.

**💙 How ML Learns**
Calculus powers optimization and training!

**What You'll Learn**


| Topic | Why It Matters | Link |
|-------|----------------|------|
| **Derivatives** | Rate of change, slopes | [Learn](#derivatives) |
| **Partial Derivatives** | Gradients in multiple dimensions | [Learn](#partial-derivatives) |
| **Gradient** | Direction of steepest ascent | [Learn](#gradients) |
| **Chain Rule** | Backpropagation! | [Learn](#chain-rule) |
| **Gradient Descent** | How models learn | [Learn](#gradient-descent) |

**✅ Where You'll Use It**
- 🎯 **Training**: Gradient descent optimization
- 🔙 **Backpropagation**: Chain rule through layers
- 📉 **Loss Functions**: Minimizing error
- ⚙️ **Hyperparameter Tuning**: Understanding learning rates
- 🧠 **Deep Learning**: All optimization algorithms

**⭐ Quick Example**
```python
## Gradient Descent in action
import numpy as np

## Loss function: L = (y - prediction)²
## Goal: Minimize loss by adjusting weights

## Starting weight
w = 0.0
learning_rate = 0.1

## True value
y = 10

## Training loop
for epoch in range(100):
    # Forward pass
    prediction = w * 5  # Simple: y = w * x where x=5
    
    # Calculate loss
    loss = (y - prediction) ** 2
    
    # Gradient (derivative of loss w.r.t. w)
    # dL/dw = 2 * (y - prediction) * (-x)
    gradient = 2 * (y - prediction) * (-5)
    
    # Update weight (move opposite to gradient)
    w = w - learning_rate * gradient
    
    if epoch % 20 == 0:
        print(f"Epoch {epoch}: w={w:.4f}, loss={loss:.4f}")

## This is calculus powering ML!
```

**→ [Start Calculus](#calculus)**

---


<a id="derivatives"></a>
### 6.1 · Derivatives

A derivative is the limit of a difference quotient and gives the local slope where it exists. The derivative of x² at x = 3 is 6, so a small change h gives approximately 6h change in f. A large step may invalidate the approximation.


<a id="single-variable"></a>
#### 6.1.1 · Single Variable

![For a function f(x), the derivative f′(x) measures change along one input. Differentiate a quadratic loss to find where its slope crosses zero. A zero slope can also occur at a maximum or a stationary inflection point, so check behavior around it.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/027-single-variable.png)

For a function f(x), the derivative f′(x) measures change along one input. Differentiate a quadratic loss to find where its slope crosses zero. A zero slope can also occur at a maximum or a stationary inflection point, so check behavior around it.


<a id="partial-derivatives"></a>
#### 6.1.2 · Partial Derivatives

![A partial derivative changes one coordinate while holding others fixed. For f(x, y) = xy², the partials are y² and 2xy. In training this exposes the effect of one parameter in the current configuration.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/028-partial-derivatives.png)

A partial derivative changes one coordinate while holding others fixed. For f(x, y) = xy², the partials are y² and 2xy. In training this exposes the effect of one parameter in the current configuration.


<a id="chain-rule"></a>
#### 6.1.3 · Chain Rule

![Loss versus weight for L=(3w−8)^2/2. At w=2 the loss is 2 and the tangent slope is −6.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/029-chain-rule.png)

Differentiate a composition by multiplying local derivatives in the correct order. If ŷ = wx and L = (ŷ − y)², then dL/dw = 2(ŷ − y)x. Backpropagation reuses these local products across a computation graph.

Take prediction z = 3w, target 8, and loss (z−8)²/2. At w = 2, z = 6 and the local derivative of loss with respect to z is −2. Multiply by dz/dw = 3 to get −6. Changing w by +0.01 changes loss by approximately −0.06; direct substitution gives 1.94045 versus 2. This finite-difference check is a practical way to debug a hand-derived gradient.


<a id="product-and-quotient-rules"></a>
#### 6.1.4 · Product and Quotient Rules

![For differentiable f and g, the derivative of fg is f′g + fg′. The quotient derivative is (f′g − fg′)/g² where g is nonzero. Keep denominator constraints explicit when differentiating normalized quantities.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/030-product-and-quotient-rules.png)

For differentiable f and g, the derivative of fg is f′g + fg′. The quotient derivative is (f′g − fg′)/g² where g is nonzero. Keep denominator constraints explicit when differentiating normalized quantities.


<a id="gradient-vector"></a>
#### 6.1.5 · Gradient Vector

![Collect all partial derivatives into one vector. Under Euclidean geometry, it points toward steepest local increase and its magnitude measures the best unit-direction slope. The negative gradient supplies a descent direction, but the step size still determines improvement.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/031-gradient-vector.png)

Collect all partial derivatives into one vector. Under Euclidean geometry, it points toward steepest local increase and its magnitude measures the best unit-direction slope. The negative gradient supplies a descent direction, but the step size still determines improvement.


<a id="integrals"></a>
### 6.2 · Integrals

![Integration adds contributions over a continuum. The area under a probability density over an interval equals the probability of landing there. For continuous variables the density height can exceed 1 even though the integrated probability cannot.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/032-integrals.png)

Integration adds contributions over a continuum. The area under a probability density over an interval equals the probability of landing there. For continuous variables the density height can exceed 1 even though the integrated probability cannot.


<a id="multivariable-calculus"></a>
### 6.3 · Multivariable Calculus

Functions with many inputs can return either a scalar loss or a vector transformation. Use gradients for scalar output sensitivity, Jacobians for vector output, and Hessians for local scalar curvature.


<a id="gradients"></a>
#### 6.3.1 · Gradients

![A linear approximation around x is f(x + δ) ≈ f(x) + ∇f(x)·δ. This connects gradients to feature sensitivity and optimization. Feature units influence the magnitude of each component, so compare derivatives with scale in mind.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/034-gradients.png)

A linear approximation around x is f(x + δ) ≈ f(x) + ∇f(x)·δ. This connects gradients to feature sensitivity and optimization. Feature units influence the magnitude of each component, so compare derivatives with scale in mind.


<a id="jacobians"></a>
#### 6.3.2 · Jacobians

![For a map from d inputs to m outputs, the Jacobian has shape m × d with one row per output. It gives the local linear transformation. Autodiff can compute Jacobian-vector products efficiently when storing a full matrix is unnecessary.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/035-jacobians.png)

For a map from d inputs to m outputs, the Jacobian has shape m × d with one row per output. It gives the local linear transformation. Autodiff can compute Jacobian-vector products efficiently when storing a full matrix is unnecessary.


<a id="hessians"></a>
#### 6.3.3 · Hessians

![The Hessian collects second partial derivatives. Its eigenvalues describe curvature along principal directions, so negative values can reveal a saddle even when the gradient is zero. Dense storage is quadratic in dimension and often impractical for large models.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/036-hessians.png)

The Hessian collects second partial derivatives. Its eigenvalues describe curvature along principal directions, so negative values can reveal a saddle even when the gradient is zero. Dense storage is quadratic in dimension and often impractical for large models.


<a id="directional-derivatives"></a>
#### 6.3.4 · Directional Derivatives

![For a unit vector u, the slope in that direction is ∇f·u. Normalize u when you want change per unit step. A direction perpendicular to the gradient produces no first-order change, although curvature can still matter.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/037-directional-derivatives.png)

For a unit vector u, the slope in that direction is ∇f·u. Normalize u when you want change per unit step. A direction perpendicular to the gradient produces no first-order change, although curvature can still matter.


<a id="optimization"></a>
### 6.4 · Optimization

Optimization minimizes a target such as empirical loss subject to possible limits. Define which variables may change and which constraints must hold. Training-loss improvements are useful evidence about fit and need separate checks for generalization.


<a id="finding-extrema"></a>
#### 6.4.1 · Finding Extrema

![Check stationary points, nondifferentiable points, and boundaries. For f(x) = x² on 〔1, 3〕, the constrained minimum is at x = 1 even though f′ is nonzero there. Curvature or convexity can help classify candidate points.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/039-finding-extrema.png)

Check stationary points, nondifferentiable points, and boundaries. For f(x) = x² on [1, 3], the constrained minimum is at x = 1 even though f′ is nonzero there. Curvature or convexity can help classify candidate points.


<a id="lagrange-multipliers"></a>
#### 6.4.2 · Lagrange Multipliers

![With a smooth equality constraint g(x) = c, candidate interior optima often satisfy ∇f = λ∇g together with the constraint, under regularity conditions. This expresses that no feasible tangent direction offers first-order improvement. Check boundary or degenerate cases separately.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/040-lagrange-multipliers.png)

With a smooth equality constraint g(x) = c, candidate interior optima often satisfy ∇f = λ∇g together with the constraint, under regularity conditions. This expresses that no feasible tangent direction offers first-order improvement. Check boundary or degenerate cases separately.


<a id="constrained-optimization"></a>
#### 6.4.3 · Constrained Optimization

![Constraints can enforce budgets, valid probabilities, or monotonic behavior. Projected updates restore feasibility after a step when projection is easy. For inequalities, optimality conditions distinguish active from inactive constraints, and reparameterization can simplify a fixed constraint.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/041-constrained-optimization.png)

Constraints can enforce budgets, valid probabilities, or monotonic behavior. Projected updates restore feasibility after a step when projection is easy. For inequalities, optimality conditions distinguish active from inactive constraints, and reparameterization can simplify a fixed constraint.


<a id="probability"></a>
## 07 · Probability

**Probability describes uncertainty; a likelihood compares parameters for fixed observed data.** A PDF value is a density, not a point probability. Independence is stronger than zero correlation. Bayes updates a prior through a likelihood; it does not remove model assumptions. MLE maximizes likelihood; MAP includes a prior. Scaling a feature does not generally make it normally distributed.

Probability models uncertainty and dependencies explicitly. Distinguish a probability assigned to an event from a frequency estimated from sampled records. The model's assumptions determine when that frequency is informative for a new case.


<a id="probability-basics"></a>
### 7.1 · Probability Basics

Specify the sample space and event before calculating. The probability of one purchase among all visits differs from the probability among users who begin checkout. An unclear denominator can turn correct arithmetic into the wrong answer.


<a id="sample-spaces-and-events"></a>
#### 7.1.1 · Sample Spaces and Events

![A sample space contains possible outcomes. An event is a subset of that space, such as draw a red card or observe one or more purchases. Define outcomes at a level that preserves the needed distinctions.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/044-sample-spaces-and-events.png)

A sample space contains possible outcomes. An event is a subset of that space, such as draw a red card or observe one or more purchases. Define outcomes at a level that preserves the needed distinctions.


<a id="probability-rules"></a>
#### 7.1.2 · Probability Rules

![Complement gives P(not A) = 1 − P(A). The probability of a union is P(A) + P(B) − P(A and B), avoiding double-counting. Add directly only for disjoint events.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/045-probability-rules.png)

Complement gives P(not A) = 1 − P(A). The probability of a union is P(A) + P(B) − P(A and B), avoiding double-counting. Add directly only for disjoint events.


<a id="conditional-probability"></a>
#### 7.1.3 · Conditional Probability

![P(A given B) = P(A and B)/P(B) when P(B) > 0. In a funnel, purchase given checkout has a different denominator than purchase given visit. Conditioning on a selected population can change apparent relationships.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/046-conditional-probability.png)

P(A given B) = P(A and B)/P(B) when P(B) > 0. In a funnel, purchase given checkout has a different denominator than purchase given visit. Conditioning on a selected population can change apparent relationships.


<a id="bayes-theorem"></a>
#### 7.1.4 · Bayes Theorem

![Posterior odds equal prior odds times the likelihood ratio. A rare event can remain unlikely after a positive signal because there are many more opportunities for false positives among non-events.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/047-bayes-theorem.png)

> **Math.** Posterior odds equal prior odds times the likelihood ratio. A rare event can remain unlikely after a positive signal because there are many more opportunities for false positives among non-events.

$$
P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}
$$


<a id="independence"></a>
#### 7.1.5 · Independence

![Independent events satisfy P(A and B) = P(A)P(B). Disjoint events with positive probabilities cannot be independent because observing one rules out the other. Independence can hold conditionally even when it fails marginally.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/048-independence.png)

Independent events satisfy P(A and B) = P(A)P(B). Disjoint events with positive probabilities cannot be independent because observing one rules out the other. Independence can hold conditionally even when it fails marginally.


<a id="random-variables"></a>
### 7.2 · Random Variables

A random variable maps each possible outcome to a number, such as basket total. Its distribution describes uncertainty about that value. A random variable's name and units remain the same even when observed values change from draw to draw.


<a id="discrete-random-variables"></a>
#### 7.2.1 · Discrete Random Variables

![Discrete outcomes have a probability mass function whose values sum to 1. Use it for counts or coded categories. For a count K, P(K ≥ 1) can often be calculated by subtracting P(K = 0) from 1.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/050-discrete-random-variables.png)

Discrete outcomes have a probability mass function whose values sum to 1. Use it for counts or coded categories. For a count K, P(K ≥ 1) can often be calculated by subtracting P(K = 0) from 1.


<a id="continuous-random-variables"></a>
#### 7.2.2 · Continuous Random Variables

![A continuous density integrates to 1. Probability comes from intervals and a single exact value has probability zero in a continuous model. Density can change with unit conversion even when event probabilities do not.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/051-continuous-random-variables.png)

A continuous density integrates to 1. Probability comes from intervals and a single exact value has probability zero in a continuous model. Density can change with unit conversion even when event probabilities do not.


<a id="expected-value"></a>
#### 7.2.3 · Expected Value

![Expectation is the probability-weighted average. A fair die has expectation 3.5 although no draw equals 3.5. Expected values add without assuming independence; this is useful for summing expected costs.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/052-expected-value.png)

Expectation is the probability-weighted average. A fair die has expectation 3.5 although no draw equals 3.5. Expected values add without assuming independence; this is useful for summing expected costs.


<a id="variance-and-standard-deviation"></a>
#### 7.2.4 · Variance and Standard Deviation

![Variance is the expected squared deviation from the mean, and its square root is standard deviation in the original units. Variance of a sum includes covariance terms, so adding individual variances is valid only when those terms vanish.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/053-variance-and-standard-deviation.png)

Variance is the expected squared deviation from the mean, and its square root is standard deviation in the original units. Variance of a sum includes covariance terms, so adding individual variances is valid only when those terms vanish.


<a id="moments"></a>
#### 7.2.5 · Moments

![Raw moments average powers of the variable, while central moments use powers of deviations from the mean. The second central moment is variance. High-order moments may be unstable or infinite for heavy-tailed distributions.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/054-moments.png)

Raw moments average powers of the variable, while central moments use powers of deviations from the mean. The second central moment is variance. High-order moments may be unstable or infinite for heavy-tailed distributions.


<a id="probability-distributions"></a>
### 7.3 · Probability Distributions

Choose a distribution by support, data-generating assumptions, and checks against observed data. A normal distribution may be convenient but can assign probability to impossible negative counts. Compare predicted spread and tails, beyond matching the mean.


<a id="discrete-distributions"></a>
#### 7.3.1 · Discrete Distributions

Discrete models describe integers or categories. Set the support and whether observations accumulate over a fixed number of trials or a fixed exposure interval. The type of randomness in the mechanism determines which distribution is plausible.


<a id="bernoulli"></a>
##### 7.3.1.1 · Bernoulli

![A Bernoulli variable records one yes/no trial with success probability p. Its mean is p and its variance is p(1−p). One visit's purchase flag is a Bernoulli outcome, even when different visits have different p.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/057-bernoulli.png)

A Bernoulli variable records one yes/no trial with success probability p. Its mean is p and its variance is p(1−p). One visit's purchase flag is a Bernoulli outcome, even when different visits have different p.


<a id="binomial"></a>
##### 7.3.1.2 · Binomial

![The binomial distribution counts successes in n independent trials with the same probability p. Its mean is np and variance is np(1−p). Repeated outcomes per customer and varying success probabilities can invalidate the simple model.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/058-binomial.png)

The binomial distribution counts successes in n independent trials with the same probability p. Its mean is np and variance is np(1−p). Repeated outcomes per customer and varying success probabilities can invalidate the simple model.


<a id="poisson"></a>
##### 7.3.1.3 · Poisson

![Poisson describes event counts with equal mean and variance λ under its model. For a constant rate r and exposure t, λ = rt. If counts vary far more than their mean, examine heterogeneity and dependence or consider an overdispersed model.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/059-poisson.png)

Poisson describes event counts with equal mean and variance λ under its model. For a constant rate r and exposure t, λ = rt. If counts vary far more than their mean, examine heterogeneity and dependence or consider an overdispersed model.


<a id="geometric"></a>
##### 7.3.1.4 · Geometric

![With constant independent success probability p, the number of trials until the first success has mean 1/p when counting the successful trial. Some definitions count failures instead and have support starting at zero. State the convention.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/060-geometric.png)

With constant independent success probability p, the number of trials until the first success has mean 1/p when counting the successful trial. Some definitions count failures instead and have support starting at zero. State the convention.


<a id="negative-binomial"></a>
##### 7.3.1.5 · Negative Binomial

![The negative binomial can describe failures before a fixed number of successes or overdispersed counts under a different parameterization. It is useful when purchase counts have greater variance than their mean. Check which mean and dispersion convention the library uses.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/061-negative-binomial.png)

The negative binomial can describe failures before a fixed number of successes or overdispersed counts under a different parameterization. It is useful when purchase counts have greater variance than their mean. Check which mean and dispersion convention the library uses.


<a id="continuous-distributions"></a>
#### 7.3.2 · Continuous Distributions

A continuous distribution models measured quantities and waiting times. Its support and shape should fit the process. For positive quantities with a long right tail, a symmetric distribution can badly misrepresent uncertainty near zero.


<a id="uniform"></a>
##### 7.3.2.1 · Uniform

![A continuous uniform distribution has constant density on 〔a, b〕. Use it for a deliberately equal density over a bounded range. Lack of knowledge alone does not ensure that uniformity is sensible or invariant to reparameterization.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/063-uniform.png)

A continuous uniform distribution has constant density on [a, b]. Use it for a deliberately equal density over a bounded range. Lack of knowledge alone does not ensure that uniformity is sensible or invariant to reparameterization.


<a id="normal-gaussian"></a>
##### 7.3.2.2 · Normal Gaussian

![The normal distribution is symmetric and parameterized by mean and variance. It models many aggregated errors and appears in large-sample approximations. Check tails and dependence before using its intervals for outlier-prone or multimodal data.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/064-normal-gaussian.png)

The normal distribution is symmetric and parameterized by mean and variance. It models many aggregated errors and appears in large-sample approximations. Check tails and dependence before using its intervals for outlier-prone or multimodal data.


<a id="exponential"></a>
##### 7.3.2.3 · Exponential

![The exponential models waiting time for a constant-rate Poisson process. Its hazard is constant and it is memoryless. A waiting process whose chances change with elapsed time needs a different model.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/065-exponential.png)

The exponential models waiting time for a constant-rate Poisson process. Its hazard is constant and it is memoryless. A waiting process whose chances change with elapsed time needs a different model.


<a id="gamma-and-beta"></a>
##### 7.3.2.4 · Gamma and Beta

![Gamma distributions model positive continuous quantities and can describe sums of exponential waits with common rate. Beta distributions live between zero and one and make convenient priors for Bernoulli probabilities. Describe shape and rate or scale explicitly to avoid mismatched parameterizations.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/066-gamma-and-beta.png)

Gamma distributions model positive continuous quantities and can describe sums of exponential waits with common rate. Beta distributions live between zero and one and make convenient priors for Bernoulli probabilities. Describe shape and rate or scale explicitly to avoid mismatched parameterizations.


<a id="chi-squared"></a>
##### 7.3.2.5 · Chi Squared

![A chi-squared variable is the sum of squares of k independent standard normal variables. It appears in classical variance inference and large-sample goodness-of-fit tests. In contingency tables ensure expected counts are adequate for the chosen approximation.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/067-chi-squared.png)

A chi-squared variable is the sum of squares of k independent standard normal variables. It appears in classical variance inference and large-sample goodness-of-fit tests. In contingency tables ensure expected counts are adequate for the chosen approximation.


<a id="t-distribution"></a>
##### 7.3.2.6 · T Distribution

![Student's t has heavier tails than normal at low degrees of freedom. It appears when inferring a normal mean with unknown standard deviation. As degrees of freedom grow the distribution approaches normal, although small samples can still require strong assumptions about data shape.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/068-t-distribution.png)

Student's t has heavier tails than normal at low degrees of freedom. It appears when inferring a normal mean with unknown standard deviation. As degrees of freedom grow the distribution approaches normal, although small samples can still require strong assumptions about data shape.


<a id="f-distribution"></a>
##### 7.3.2.7 · F Distribution

![An F variable is the ratio of independent chi-squared variables divided by respective degrees of freedom. It appears in ANOVA and nested-model comparisons. Denominator and numerator degrees of freedom matter, and the classical derivation uses model assumptions about error variance.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/069-f-distribution.png)

An F variable is the ratio of independent chi-squared variables divided by respective degrees of freedom. It appears in ANOVA and nested-model comparisons. Denominator and numerator degrees of freedom matter, and the classical derivation uses model assumptions about error variance.


<a id="multivariate-distributions"></a>
#### 7.3.3 · Multivariate Distributions

![A multivariate distribution models several variables together and encodes dependence. In the multivariate normal, covariance determines linear dependence and zero cross-covariance implies independence. For other joint distributions, nonlinear dependence can remain.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/070-multivariate-distributions.png)

A multivariate distribution models several variables together and encodes dependence. In the multivariate normal, covariance determines linear dependence and zero cross-covariance implies independence. For other joint distributions, nonlinear dependence can remain.


<a id="joint-and-marginal-distributions"></a>
### 7.4 · Joint and Marginal Distributions

![A joint distribution gives probabilities across variables together. A marginal sums or integrates out the others, and conditioning fixes observed information. Two data processes can share all one-dimensional marginals while differing dramatically in how variables co-occur.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/071-joint-and-marginal-distributions.png)

A joint distribution gives probabilities across variables together. A marginal sums or integrates out the others, and conditioning fixes observed information. Two data processes can share all one-dimensional marginals while differing dramatically in how variables co-occur.


<a id="covariance-and-correlation"></a>
### 7.5 · Covariance and Correlation

![Covariance measures signed linear co-movement in product units. Pearson correlation divides by both standard deviations and lies between −1 and 1 when defined. Zero correlation can miss nonlinear dependence, and strong correlation by itself does not establish causality.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/072-covariance-and-correlation.png)

Covariance measures signed linear co-movement in product units. Pearson correlation divides by both standard deviations and lies between −1 and 1 when defined. Zero correlation can miss nonlinear dependence, and strong correlation by itself does not establish causality.


<a id="law-of-large-numbers-and-clt"></a>
### 7.6 · Law of Large Numbers and CLT

![The law of large numbers says a sample mean converges to its expectation under suitable assumptions. The central limit theorem describes the standardized fluctuation toward a normal distribution, commonly for independent identical sampling with finite variance. Data clustering or heavy tails can invalidate a naive standard error.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/073-law-of-large-numbers-and-clt.png)

The law of large numbers says a sample mean converges to its expectation under suitable assumptions. The central limit theorem describes the standardized fluctuation toward a normal distribution, commonly for independent identical sampling with finite variance. Data clustering or heavy tails can invalidate a naive standard error.


<a id="optimization-theory"></a>
## 08 · Optimization Theory

Optimization methods choose steps using derivatives, curvature, constraints, or samples. A reliable run checks learning rate, scaling, and validation behavior. Faster training loss reduction is not enough when the final model performs worse on realistic holdouts.


<a id="gradient-descent"></a>
### 8.1 · Gradient Descent

Set θ ← θ − η∇L(θ). The gradient supplies direction and η supplies step size. On L(θ) = θ², η = 0.1 multiplies θ by 0.8 each iteration, while a rate above 1 makes the magnitude grow.

**Worked process — Gradient descent follows the local slope of an objective**

![Gradient descent follows the local slope of an objective. One example x=2, y=5; prediction=wx; w=1; L=½(wx−y)²; η=.1. Prediction=2; residual=−3. dL/dw=(2−5)×2=−6. New w=1+.6=1.6. New prediction=3.2; loss falls from 4.5 to 1.62. A different step size changes how far the parameter moves.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/096-gradient-descent-worked-calculation.png)

One example x=2, y=5; prediction=wx; w=1; L=½(wx−y)²; η=.1.

Use the chain rule to differentiate the loss with respect to the weight, then step opposite that derivative.

Prediction=2; residual=−3. dL/dw=(2−5)×2=−6. New w=1+.6=1.6.

New prediction=3.2; loss falls from 4.5 to 1.62. A different step size changes how far the parameter moves.

**When this helps.** Check gradients numerically on a tiny example before trusting a more complex optimizer.

**Check before applying.** A local decrease in one toy objective does not establish convergence for every learning rate or nonconvex model.

$$
\nabla_wL=(wx-y)x,\quad w_{new}=w-\eta\nabla_wL.
$$


<a id="batch-gradient-descent"></a>
#### 8.1.1 · Batch Gradient Descent

![Compute the gradient over the full dataset before each update. This gives a deterministic direction for a fixed model and data, useful for small problems. Full passes can be too expensive for large datasets, and deterministic does not imply speed.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/076-batch-gradient-descent.png)

Compute the gradient over the full dataset before each update. This gives a deterministic direction for a fixed model and data, useful for small problems. Full passes can be too expensive for large datasets, and deterministic does not imply speed.


<a id="stochastic-gradient-descent"></a>
#### 8.1.2 · Stochastic Gradient Descent

![Estimate a gradient from a randomly sampled example. Updates are cheap and variable. Use shuffled or suitable random sampling, and tune the learning rate to balance progress with noise. A single noisy update need not reduce the full objective.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/077-stochastic-gradient-descent.png)

Estimate a gradient from a randomly sampled example. Updates are cheap and variable. Use shuffled or suitable random sampling, and tune the learning rate to balance progress with noise. A single noisy update need not reduce the full objective.


<a id="mini-batch-gradient-descent"></a>
#### 8.1.3 · Mini Batch Gradient Descent

![Average a small batch of example gradients for one update. This combines vectorized computation with more frequent steps than a full pass. Batch size changes resource use and gradient variability, so changing it can require retuning the schedule.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/078-mini-batch-gradient-descent.png)

Average a small batch of example gradients for one update. This combines vectorized computation with more frequent steps than a full pass. Batch size changes resource use and gradient variability, so changing it can require retuning the schedule.


<a id="learning-rate-strategies"></a>
#### 8.1.4 · Learning Rate Strategies

![Try a sensible constant rate first and monitor divergence or stalls. Warmup starts gently, decay permits smaller later steps, and a validation-driven schedule reduces rate when progress levels off. Compare equal compute budgets and account for noisy validation measurements.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/079-learning-rate-strategies.png)

Try a sensible constant rate first and monitor divergence or stalls. Warmup starts gently, decay permits smaller later steps, and a validation-driven schedule reduces rate when progress levels off. Compare equal compute budgets and account for noisy validation measurements.


<a id="advanced-optimizers"></a>
### 8.2 · Advanced Optimizers

Momentum reuses update direction, while adaptive methods adjust coordinate-wise scale using gradient history. They solve optimization difficulties such as narrow valleys or uneven gradients. Choose by convergence, memory cost, and realistic held-out results rather than defaults alone.


<a id="momentum"></a>
#### 8.2.1 · Momentum

![Track an exponentially weighted average of gradients or a velocity update. Persistent directions accumulate, while oscillating directions cancel. It can accelerate along a valley but overshoot if the learning rate and momentum are both too high.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/081-momentum.png)

Track an exponentially weighted average of gradients or a velocity update. Persistent directions accumulate, while oscillating directions cancel. It can accelerate along a valley but overshoot if the learning rate and momentum are both too high.


<a id="adagrad"></a>
#### 8.2.2 · AdaGrad

![Accumulate squared gradients per coordinate and divide updates by the square root of their history plus a stabilizer. Rarely updated coordinates retain a larger effective rate. The unbounded accumulated history can make updates too small in long runs.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/082-adagrad.png)

Accumulate squared gradients per coordinate and divide updates by the square root of their history plus a stabilizer. Rarely updated coordinates retain a larger effective rate. The unbounded accumulated history can make updates too small in long runs.


<a id="rmsprop"></a>
#### 8.2.3 · RMSprop

![Use a decaying average of squared gradients so old gradients gradually lose influence. This keeps adaptive scaling responsive when gradients change. Choose the averaging constant and epsilon with numerical stability and noise in mind.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/083-rmsprop.png)

Use a decaying average of squared gradients so old gradients gradually lose influence. This keeps adaptive scaling responsive when gradients change. Choose the averaging constant and epsilon with numerical stability and noise in mind.


<a id="adam"></a>
#### 8.2.4 · Adam

![Adam combines an exponential average of gradients with an exponential average of squared gradients, using early-step bias corrections. It is a practical default for many neural networks. Inspect step sizes, sensitivity, and validation rather than assuming its defaults are optimal.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/084-adam.png)

Adam combines an exponential average of gradients with an exponential average of squared gradients, using early-step bias corrections. It is a practical default for many neural networks. Inspect step sizes, sensitivity, and validation rather than assuming its defaults are optimal.


<a id="adamw"></a>
#### 8.2.5 · AdamW

![AdamW applies weight decay separately from the adaptive gradient update. This prevents the adaptive per-coordinate scaling from changing how the decay itself acts. Tune decay and learning rate jointly and define which parameters should receive decay.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/085-adamw.png)

AdamW applies weight decay separately from the adaptive gradient update. This prevents the adaptive per-coordinate scaling from changing how the decay itself acts. Tune decay and learning rate jointly and define which parameters should receive decay.


<a id="convex-optimization"></a>
### 8.3 · Convex Optimization

![A convex objective lies below the chord connecting points, and over a convex feasible set a local minimum is global. Strong convexity can imply uniqueness. Gradient descent still needs appropriate step conditions even when no bad local minima exist.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/086-convex-optimization.png)

A convex objective lies below the chord connecting points, and over a convex feasible set a local minimum is global. Strong convexity can imply uniqueness. Gradient descent still needs appropriate step conditions even when no bad local minima exist.


<a id="non-convex-optimization"></a>
### 8.4 · Non Convex Optimization

![Nonconvex surfaces can contain saddle points or several minima. Neural networks commonly use gradient methods despite the lack of a simple global guarantee. Compare several seeds when instability affects decisions and monitor the validation objective.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/087-non-convex-optimization.png)

Nonconvex surfaces can contain saddle points or several minima. Neural networks commonly use gradient methods despite the lack of a simple global guarantee. Compare several seeds when instability affects decisions and monitor the validation objective.


<a id="additional-mathematical-foundations"></a>
## 09 · Additional Mathematical Foundations

Rank, likelihood, entropy, and simulation connect the earlier methods to modeling decisions. They explain when columns repeat information, how data supports parameters, and how to check an analytic result numerically.


<a id="rank-conditioning-and-numerical-stability"></a>
### 9.1 · Rank Conditioning and Numerical Stability

![Rank counts independent directions. Conditioning measures sensitivity when small input errors produce large solution changes. Nearly parallel feature columns can produce unstable coefficients even when predictions look good. Inspect singular values and consider regularization or a stable factorization.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/089-rank-conditioning-and-numerical-stability.png)

Rank counts independent directions. Conditioning measures sensitivity when small input errors produce large solution changes. Nearly parallel feature columns can produce unstable coefficients even when predictions look good. Inspect singular values and consider regularization or a stable factorization.


<a id="projections-orthogonality-and-least-squares"></a>
### 9.2 · Projections Orthogonality and Least Squares

![Least squares projects a target vector onto the span of feature columns. At the solution with the usual Euclidean loss, the residual is perpendicular to that span, so Aᵀ(Ax − b) = 0. QR or SVD is often a safer implementation than solving the normal equations directly.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/090-projections-orthogonality-and-least-squares.png)

Least squares projects a target vector onto the span of feature columns. At the solution with the usual Euclidean loss, the residual is perpendicular to that span, so Aᵀ(Ax − b) = 0. QR or SVD is often a safer implementation than solving the normal equations directly.


<a id="likelihood-log-likelihood-mle-and-map"></a>
### 9.3 · Likelihood Log Likelihood MLE and MAP

![Likelihood evaluates observed data as a function of parameters. Maximum likelihood maximizes that function, while MAP maximizes likelihood times prior. Logs turn products into sums and preserve the maximizer. With probability densities, likelihood is not itself a probability distribution over parameter values.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/091-likelihood-log-likelihood-mle-and-map.png)

Likelihood evaluates observed data as a function of parameters. Maximum likelihood maximizes that function, while MAP maximizes likelihood times prior. Logs turn products into sums and preserve the maximizer. With probability densities, likelihood is not itself a probability distribution over parameter values.


<a id="entropy-cross-entropy-and-kl-divergence"></a>
### 9.4 · Entropy Cross Entropy and KL Divergence

![Entropy measures average surprise under a distribution. Cross-entropy evaluates observations from one distribution using another's probabilities. KL divergence is their difference with the same reference distribution and measures directional mismatch. Predicting zero probability for an event that can occur produces an infinite log penalty.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/092-entropy-cross-entropy-and-kl-divergence.png)

Entropy measures average surprise under a distribution. Cross-entropy evaluates observations from one distribution using another's probabilities. KL divergence is their difference with the same reference distribution and measures directional mismatch. Predicting zero probability for an event that can occur produces an infinite log penalty.


<a id="numerical-gradient-checking"></a>
### 9.5 · Numerical Gradient Checking

![Compare an analytic derivative with a centered difference, using (f(x+h) − f(x−h))/(2h). Test a few coordinates or directions on deterministic small inputs. Excessively small h causes cancellation, while too large h gives approximation error and nonsmooth points can disagree legitimately.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/093-numerical-gradient-checking.png)

Compare an analytic derivative with a centered difference, using (f(x+h) − f(x−h))/(2h). Test a few coordinates or directions on deterministic small inputs. Excessively small h causes cancellation, while too large h gives approximation error and nonsmooth points can disagree legitimately.


<a id="monte-carlo-simulation-and-rejection-sampling"></a>
### 9.6 · Monte Carlo Simulation and Rejection Sampling

![Monte Carlo averages repeated simulated outcomes to estimate an expectation, with standard error often decreasing as 1/√n for independent finite-variance draws. Rejection sampling can turn proposals into target draws using an envelope bound. It is inefficient when the proposal rarely lands where the target has mass.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/094-monte-carlo-simulation-and-rejection-sampling.png)

Monte Carlo averages repeated simulated outcomes to estimate an expectation, with standard error often decreasing as 1/√n for independent finite-variance draws. Rejection sampling can turn proposals into target draws using an envelope bound. It is inefficient when the proposal rarely lands where the target has mass.


<a id="practical-case"></a>
## 10 · Follow the gradient across one rental prediction

![Situation. Let z = wx + b, taking x = 2, w = 3, b = 1, and a target of 9. Prediction is 7. Use squared loss divided by two so the gradient with respect to z is z − y = −2. Reason through it. The chain rule multiplies by x for the weight: dL/dw = −4. With learning rate 0.1, update w to 3.4 and b to 1.2. The new prediction is 8 and the loss falls from 2 to 0.5. Verify. A large step can overshoot. On a multifeature dataset, features of very different magnitude distort the effective step size. Compare training curves with and without scaling, using the same initialization and sample order.](../../images/curriculum/01-Foundations/02-Mathematics/Mathematics-for-Data-and-AI/095-practical-case.png)

Let z = wx + b, taking x = 2, w = 3, b = 1, and a target of 9. Prediction is 7. Use squared loss divided by two so the gradient with respect to z is z − y = −2.

The chain rule multiplies by x for the weight: dL/dw = −4. With learning rate 0.1, update w to 3.4 and b to 1.2. The new prediction is 8 and the loss falls from 2 to 0.5.

A large step can overshoot. On a multifeature dataset, features of very different magnitude distort the effective step size. Compare training curves with and without scaling, using the same initialization and sample order.


<a id="math-mathematics-for-machine-learning"></a>
## 11 · MATHEMATICS FOR MACHINE LEARNING

**⭐ THE FOUNDATION OF AI/ML!**
You CAN'T truly understand ML without the math! This is what separates good from great ML engineers.

**Time to Complete:** 4-6 weeks  
**Difficulty:** ⭐⭐⭐ Medium-Hard  
**Interview Weight:** ⭐⭐⭐ CRITICAL for serious ML roles!

---


<a id="math-probability--statistics"></a>
## 12 · PROBABILITY & STATISTICS

**💙 Dealing with Uncertainty**
ML is all about probabilities!


<a id="math-what-youll-learn"></a>
### 12.1 · What You'll Learn

| Topic | Why It Matters | Link |
|-------|----------------|------|
| **Probability Basics** | Foundation of ML | [Learn](#probability-basics) |
| **Bayes' Theorem** | Naive Bayes classifier | [Learn](#bayes-theorem) |
| **Distributions** | Data modeling | [Learn](#probability-distributions) |
| **Expectation & Variance** | Understanding data | [Learn](#expected-value) |
| **Maximum Likelihood** | Parameter estimation | [Learn](#likelihood-log-likelihood-mle-and-map) |

**✅ Where You'll Use It**
- 🎲 **Predictions**: Output probabilities
- 📊 **Naive Bayes**: Direct application
- 🎯 **Logistic Regression**: Probability modeling
- 🔮 **Bayesian ML**: Prior and posterior
- 🎰 **Reinforcement Learning**: Probability distributions

**⭐ Quick Example**
```python
## Bayes' Theorem for classification
## P(Class|Features) = P(Features|Class) * P(Class) / P(Features)

## Email spam detection example
## Given: Email contains word "FREE"
## Find: Probability it's spam

## Known probabilities
P_spam = 0.3  # 30% of emails are spam
P_free_given_spam = 0.7  # 70% of spam contains "FREE"
P_free_given_not_spam = 0.05  # 5% of legit emails contain "FREE"

## Calculate P(FREE)
P_free = (P_free_given_spam * P_spam + 
          P_free_given_not_spam * (1 - P_spam))

## Bayes' Theorem
P_spam_given_free = (P_free_given_spam * P_spam) / P_free

print(f"Probability email is spam: {P_spam_given_free:.2%}")
## Output: 87.50%

## This is probability in action!
```

**→ [Start Probability](#probability)**

---


<a id="math-recommended-order"></a>
### 12.2 · Recommended Order

```mermaid
graph TD
    A[Week 1-2: Linear Algebra] --> B[Week 3-4: Calculus]
    B --> C[Week 5-6: Probability]
    C --> D[Start ML!]
    
    A --> E[Focus on:<br/>Matrices<br/>Dot Products<br/>Transformations]
    B --> F[Focus on:<br/>Gradients<br/>Chain Rule<br/>Optimization]
    C --> G[Focus on:<br/>Distributions<br/>Bayes Theorem<br/>Expectation]
    
    style A fill:#c8e6c9
    style B fill:#bbdefb
    style C fill:#fff9c4
    style D fill:#ffd700
```


<a id="math-study-tips"></a>
### 12.3 · Study Tips

**✅ Effective Learning**

**1. Theory + Code Together**
```
❌ DON'T: Just memorize formulas
✅ DO: Implement in Python/NumPy

Example: Learn matrix multiplication
→ Understand the math
→ Code it in NumPy
→ See it in neural network
```

**2. Visualize Everything**
```
- Use matplotlib for plots
- Draw vectors and matrices
- Visualize gradients
- Plot probability distributions
```

**3. Connect to ML**
```
For each concept, ask:
"Where is this used in ML?"

Example:
Eigenvalues → PCA → Dimensionality Reduction
Gradients → Backprop → Training Neural Nets
Bayes → Naive Bayes → Text Classification
```

---


<a id="math-what-you-need-for-different-ml-roles"></a>
## 13 · WHAT YOU NEED FOR DIFFERENT ML ROLES

**💙 Math Requirements by Level**


<a id="math-entry-level-data-scientist"></a>
### 13.1 · Entry Level Data Scientist

**✅ Must Know (80% focus)**
- ✅ Basic linear algebra (vectors, matrices, dot product)
- ✅ Descriptive statistics
- ✅ Probability basics
- ✅ Basic calculus (derivatives)

**Focus:** Understanding concepts > Proofs


<a id="math-ml-engineer"></a>
### 13.2 · ML Engineer

**⭐ Must Know (100% focus)**
- ✅ All linear algebra (including eigen, SVD)
- ✅ Calculus (gradients, chain rule)
- ✅ Probability (distributions, Bayes)
- ✅ Optimization basics

**Focus:** Implementation > Theory


<a id="math-research--phd-level"></a>
### 13.3 · Research / PhD Level

**🔮 Advanced (150% focus)**
- ✅ All above topics deeply
- ✅ Convex optimization
- ✅ Information theory
- ✅ Measure theory
- ✅ Functional analysis

**Focus:** Proofs + Theory + Novel Methods

---


<a id="math-books"></a>
### 13.4 · Books

- 📘 "Mathematics for Machine Learning" (Free PDF online)
- 📗 "Linear Algebra and Its Applications" - Gilbert Strang
- 📕 "Calculus" - Michael Spivak (if you want deep understanding)


<a id="math-online-courses"></a>
### 13.5 · Online Courses

- 🎥 3Blue1Brown (YouTube) - Best visualizations!
- 🎥 Khan Academy - Comprehensive basics
- 🎥 MIT OpenCourseWare - Gilbert Strang's lectures


<a id="math-practice"></a>
### 13.6 · Practice

- 📝 Do exercises in NumPy
- 📝 Implement ML algorithms from scratch
- 📝 Read ML papers and understand the math

---


<a id="math-the-language-of-uncertainty"></a>
## 14 · The Language of Uncertainty

**⭐ ML IS ALL ABOUT PROBABILITIES!**
Every prediction is a probability! Understanding uncertainty is critical for ML.

**Time to Complete:** 1-2 weeks  
**Difficulty:** ⭐⭐⭐ Medium  
**Interview Weight:** ⭐⭐⭐⭐ VERY HIGH for ML roles!

---


<a id="math-probability-basics"></a>
## 15 · PROBABILITY BASICS

**💙 What is Probability?**
Probability measures the likelihood of an event occurring. It's a number between 0 and 1.

```
0 = Impossible
1 = Certain

0.5 = Equally likely to happen or not
```


<a id="math-key-concepts"></a>
### 15.1 · Key Concepts

**💡 Fundamental Rules**
```
1. Probability Range:
   0 ≤ P(Event) ≤ 1

2. Sum Rule:
   P(All possible outcomes) = 1

3. Complement Rule:
   P(NOT A) = 1 - P(A)

4. Addition Rule (Mutually Exclusive):
   P(A OR B) = P(A) + P(B)

5. Multiplication Rule (Independent):
   P(A AND B) = P(A) × P(B)
```

**✅ Simple Examples**
```python
import numpy as np

## Coin flip
P_heads = 0.5
P_tails = 0.5
P_total = P_heads + P_tails  # = 1.0

## Two coin flips (independent)
P_two_heads = P_heads * P_heads  # = 0.25

## Dice roll
P_rolling_3 = 1/6  # ≈ 0.167
P_rolling_even = 3/6  # = 0.5 (2, 4, or 6)

## NOT rolling 3
P_not_3 = 1 - P_rolling_3  # = 5/6

print(f"P(heads) = {P_heads}")
print(f"P(two heads) = {P_two_heads}")
print(f"P(rolling 3) = {P_rolling_3:.3f}")
print(f"P(not 3) = {P_not_3:.3f}")
```

**⭐ In Machine Learning**
```python
## Binary classification: Logistic regression outputs probability
from sklearn.linear_model import LogisticRegression
import numpy as np

## Training data
X = np.array([[1, 2], [2, 3], [3, 4], [5, 6], [6, 7]])
y = np.array([0, 0, 0, 1, 1])  # Binary labels

## Train model
model = LogisticRegression()
model.fit(X, y)

## Predict PROBABILITIES (not just class!)
X_test = np.array([[4, 5]])
probabilities = model.predict_proba(X_test)

print(f"P(class=0) = {probabilities[0][0]:.3f}")  # ~0.45
print(f"P(class=1) = {probabilities[0][1]:.3f}")  # ~0.55
print(f"Sum = {probabilities[0].sum()}")          # 1.0

## This is probability in action!
## ML models output probabilities, not certainties!
```

---


<a id="math-bayes-theorem"></a>
## 16 · BAYES' THEOREM

**⚠️ ONE OF THE MOST IMPORTANT FORMULAS IN ML!**

**💙 What is Bayes' Theorem?**
A way to update probabilities based on new evidence.


<a id="math-the-formula"></a>
### 16.1 · The Formula

```
P(A|B) = P(B|A) × P(A) / P(B)

In words:
P(Hypothesis|Evidence) = P(Evidence|Hypothesis) × P(Hypothesis) / P(Evidence)

Or in ML terms:
P(Class|Data) = P(Data|Class) × P(Class) / P(Data)

Posterior = Likelihood × Prior / Evidence
```


<a id="math-visual-understanding"></a>
### 16.2 · Visual Understanding

```mermaid
graph LR
    A[Prior<br/>P(Class)] --> B[New Evidence<br/>P(Data|Class)]
    B --> C[Posterior<br/>P(Class|Data)]
    
    C --> D[Updated<br/>Belief!]
    
    style A fill:#fff9c4
    style B fill:#bbdefb
    style C fill:#c8e6c9
    style D fill:#ffd700
```

**✅ Classic Example: Medical Test**
```python
## Disease detection
## Given: Test is positive
## Find: Probability of having disease

## Known probabilities:
P_disease = 0.01           # 1% of people have disease (Prior)
P_positive_given_disease = 0.99  # Test is 99% accurate (True Positive)
P_positive_given_healthy = 0.05  # 5% false positive rate

## Calculate P(positive) - Total probability
P_positive = (P_positive_given_disease * P_disease + 
              P_positive_given_healthy * (1 - P_disease))

print(f"P(positive) = {P_positive:.4f}")  # 0.0594

## Bayes' Theorem: P(disease|positive)
P_disease_given_positive = (P_positive_given_disease * P_disease) / P_positive

print(f"\nGiven positive test:")
print(f"P(disease|positive) = {P_disease_given_positive:.2%}")  # 16.64%

## Surprising! Only 16.64% chance despite 99% accurate test!
## Why? Disease is rare (1%), so most positives are false alarms
```

**⭐ Spam Email Detection (Naive Bayes)**
```python
import numpy as np

## Spam detection using Bayes' Theorem

## Prior probabilities
P_spam = 0.3        # 30% of emails are spam
P_not_spam = 0.7    # 70% are legitimate

## Likelihoods: Word appears in email
word = "FREE"
P_word_given_spam = 0.7       # 70% of spam contains "FREE"
P_word_given_not_spam = 0.05  # 5% of legit emails contain "FREE"

## Calculate P(word) - Evidence
P_word = (P_word_given_spam * P_spam + 
          P_word_given_not_spam * P_not_spam)

## Bayes' Theorem: P(spam|word)
P_spam_given_word = (P_word_given_spam * P_spam) / P_word

print(f"Email contains '{word}'")
print(f"P(spam|{word}) = {P_spam_given_word:.2%}")  # 85.71%

## Now with multiple words (Naive Bayes assumption: words are independent)
words = ["FREE", "WIN", "CLICK"]
P_words_given_spam = 0.7 * 0.6 * 0.5        # = 0.21
P_words_given_not_spam = 0.05 * 0.01 * 0.1  # = 0.00005

P_words = (P_words_given_spam * P_spam + 
           P_words_given_not_spam * P_not_spam)

P_spam_given_words = (P_words_given_spam * P_spam) / P_words

print(f"\nEmail contains {words}")
print(f"P(spam|words) = {P_spam_given_words:.2%}")  # 99.94%

## This is how Naive Bayes classifier works!
```

**💎 Interview Question: Bayes' Theorem**

**Q: Explain Bayes' Theorem and its use in ML**

**Perfect Answer:**
"Bayes' Theorem updates probabilities based on new evidence:

P(A|B) = P(B|A) × P(A) / P(B)

Components:
- **Prior P(A)**: Initial belief before evidence
- **Likelihood P(B|A)**: Probability of evidence given hypothesis
- **Posterior P(A|B)**: Updated belief after seeing evidence

ML Applications:

1. **Naive Bayes Classifier**:
   - Text classification (spam detection)
   - Assumes features are independent (naive assumption)
   - Very fast and works well despite strong assumption

2. **Bayesian Networks**:
   - Model dependencies between variables
   - Medical diagnosis, fault detection

3. **Bayesian Optimization**:
   - Hyperparameter tuning
   - Sequential model-based optimization

Example: Spam detection
- Prior: 30% emails are spam
- See word 'FREE' (evidence)
- Update to: 86% chance it's spam

Key insight: Start with prior belief, update with evidence!"

---


<a id="math-random-variables"></a>
## 17 · RANDOM VARIABLES

**💙 What is a Random Variable?**
A variable whose value depends on random chance. It maps outcomes to numbers.


<a id="math-types"></a>
### 17.1 · Types

```
Discrete Random Variable:
- Countable values
- Examples: Coin flips (0 or 1), Dice (1-6), Number of customers

Continuous Random Variable:
- Any value in a range
- Examples: Height, Temperature, Time
```

**✅ Discrete Random Variable**
```python
import numpy as np
import matplotlib.pyplot as plt

## Dice roll - Discrete random variable
## X = outcome of rolling a die

outcomes = [1, 2, 3, 4, 5, 6]
probabilities = [1/6, 1/6, 1/6, 1/6, 1/6, 1/6]

## Probability Mass Function (PMF)
print("Dice Roll PMF:")
for outcome, prob in zip(outcomes, probabilities):
    print(f"P(X={outcome}) = {prob:.3f}")

## Simulate 1000 rolls
rolls = np.random.choice(outcomes, size=1000, p=probabilities)

## Visualize
plt.hist(rolls, bins=6, density=True, alpha=0.7, edgecolor='black')
plt.xlabel('Outcome')
plt.ylabel('Probability')
plt.title('Dice Roll Distribution')
plt.show()

print(f"\nAverage roll: {rolls.mean():.2f}")  # ~3.5
```

**✅ Continuous Random Variable**
```python
import numpy as np
import matplotlib.pyplot as plt

## Height - Continuous random variable
## X = person's height

## Generate heights from normal distribution
mean_height = 170  # cm
std_height = 10    # cm

heights = np.random.normal(mean_height, std_height, 1000)

## Probability Density Function (PDF)
plt.hist(heights, bins=30, density=True, alpha=0.7, edgecolor='black')
plt.xlabel('Height (cm)')
plt.ylabel('Density')
plt.title('Height Distribution')
plt.show()

## For continuous: P(X = exact value) = 0
## Instead: P(a < X < b) = area under PDF curve

## Probability between 165 and 175 cm
prob = np.sum((heights > 165) & (heights < 175)) / len(heights)
print(f"P(165 < Height < 175) = {prob:.2%}")  # ~68% (1 std dev)
```

---


<a id="math-probability-distributions"></a>
## 18 · PROBABILITY DISTRIBUTIONS

**💙 What are Distributions?**
Mathematical functions that describe how probabilities are distributed across possible values.

```mermaid
graph TD
    A[Distributions] --> B[Discrete]
    A --> C[Continuous]
    
    B --> D[Binomial<br/>Bernoulli<br/>Poisson]
    C --> E[Normal/Gaussian<br/>Uniform<br/>Exponential]
    
    style A fill:#bbdefb
    style B fill:#c8e6c9
    style C fill:#fff9c4
```


<a id="math-normal-distribution-gaussian"></a>
### 18.1 · Normal Distribution (Gaussian)

**⭐ MOST IMPORTANT DISTRIBUTION IN ML!**

```
Bell curve - Most data in nature follows this!

Properties:
- Symmetric around mean (μ)
- Spread controlled by standard deviation (σ)
- 68% within 1σ, 95% within 2σ, 99.7% within 3σ
```

```
         Normal Distribution
              
       *****
      *     *
     *       *
    *         *    68% within ±1σ
   *           *   95% within ±2σ
  *             *  99.7% within ±3σ
 *_______________*
μ-3σ  μ-1σ  μ  μ+1σ μ+3σ
```

**✅ Normal Distribution in Code**
```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

## Parameters
mean = 0
std = 1  # Standard normal distribution

## Generate samples
samples = np.random.normal(mean, std, 1000)

## Probability Density Function
x = np.linspace(-4, 4, 100)
pdf = stats.norm.pdf(x, mean, std)

## Plot
plt.figure(figsize=(10, 6))
plt.hist(samples, bins=30, density=True, alpha=0.6, label='Samples')
plt.plot(x, pdf, 'r-', linewidth=2, label='PDF')
plt.xlabel('Value')
plt.ylabel('Density')
plt.title('Normal Distribution')
plt.legend()
plt.grid(True, alpha=0.3)
plt.show()

## Calculate probabilities
## P(X < 1)
prob_less_than_1 = stats.norm.cdf(1, mean, std)
print(f"P(X < 1) = {prob_less_than_1:.2%}")  # 84.13%

## P(-1 < X < 1) - Within 1 standard deviation
prob_within_1std = stats.norm.cdf(1, mean, std) - stats.norm.cdf(-1, mean, std)
print(f"P(-1 < X < 1) = {prob_within_1std:.2%}")  # 68.27%
```

**⭐ Why Normal Distribution Matters in ML**
```python
## 1. Central Limit Theorem
## Average of large samples follows normal distribution!

## Roll dice 1000 times, average groups of 30
averages = []
for _ in range(1000):
    dice_rolls = np.random.randint(1, 7, 30)
    averages.append(dice_rolls.mean())

## Averages are normally distributed!
plt.hist(averages, bins=30, density=True, alpha=0.7)
plt.title('Distribution of Averages (CLT)')
plt.xlabel('Average')
plt.show()

## 2. Feature Normalization
## ML models work better when features are normally distributed
from sklearn.preprocessing import StandardScaler

data = np.array([[100], [150], [200], [250], [300]])
scaler = StandardScaler()
normalized = scaler.fit_transform(data)

print("Normalized data (mean=0, std=1):")
print(normalized.flatten())  # [-1.41, -0.71, 0, 0.71, 1.41]

## 3. Gaussian Naive Bayes
## Assumes features follow normal distribution
from sklearn.naive_bayes import GaussianNB

## This classifier assumes P(feature|class) is Gaussian!
```


<a id="math-binomial-distribution"></a>
### 18.2 · Binomial Distribution

**💙 For Repeated Yes/No Trials**

```
Number of successes in n independent trials
Each trial has probability p

Example: Flip coin 10 times, count heads
```

**✅ Binomial Distribution**
```python
from scipy import stats
import numpy as np
import matplotlib.pyplot as plt

## Flip coin 10 times, probability of heads = 0.5
n = 10  # Number of trials
p = 0.5  # Probability of success

## PMF: Probability of exactly k heads
k_values = range(0, n+1)
probabilities = [stats.binom.pmf(k, n, p) for k in k_values]

plt.bar(k_values, probabilities)
plt.xlabel('Number of Heads')
plt.ylabel('Probability')
plt.title(f'Binomial Distribution (n={n}, p={p})')
plt.show()

## Examples:
## P(exactly 5 heads)
print(f"P(5 heads) = {stats.binom.pmf(5, n, p):.3f}")  # 0.246

## P(at most 3 heads)
print(f"P(≤3 heads) = {stats.binom.cdf(3, n, p):.3f}")  # 0.172

## Expected value: E[X] = n × p
expected = n * p
print(f"Expected heads: {expected}")  # 5.0
```


<a id="math-poisson-distribution"></a>
### 18.3 · Poisson Distribution

**💙 For Counting Events in Fixed Interval**

```
Number of events occurring in fixed time/space

Examples:
- Number of emails per hour
- Number of customers per day
- Number of bugs per 1000 lines of code
```

**✅ Poisson Distribution**
```python
from scipy import stats

## Average 3 customers per hour
lambda_rate = 3

## P(exactly k customers in next hour)
for k in range(8):
    prob = stats.poisson.pmf(k, lambda_rate)
    print(f"P({k} customers) = {prob:.3f}")

## Visualize
k_values = range(0, 12)
probabilities = [stats.poisson.pmf(k, lambda_rate) for k in k_values]

plt.bar(k_values, probabilities)
plt.xlabel('Number of Customers')
plt.ylabel('Probability')
plt.title(f'Poisson Distribution (λ={lambda_rate})')
plt.show()
```

---


<a id="math-expectation-and-variance"></a>
## 19 · EXPECTATION AND VARIANCE

**💙 Describing a Distribution**


<a id="math-expectation-mean"></a>
### 19.1 · Expectation (Mean)

```
Expected Value E[X] = Average outcome if repeated many times

Discrete: E[X] = Σ x·P(X=x)
Continuous: E[X] = ∫ x·f(x) dx

It's the "center" of the distribution
```


<a id="math-variance"></a>
### 19.2 · Variance

```
Variance Var(X) = Average squared distance from mean
Var(X) = E[(X - μ)²] = E[X²] - (E[X])²

Standard Deviation σ = √Var(X)

It measures "spread" of the distribution
```

**✅ Computing Expectation & Variance**
```python
import numpy as np

## Dice roll
outcomes = np.array([1, 2, 3, 4, 5, 6])
probabilities = np.array([1/6, 1/6, 1/6, 1/6, 1/6, 1/6])

## Expectation: E[X] = Σ x·P(x)
expectation = np.sum(outcomes * probabilities)
print(f"E[X] = {expectation}")  # 3.5

## Variance: E[X²] - (E[X])²
E_X_squared = np.sum(outcomes**2 * probabilities)
variance = E_X_squared - expectation**2
std_dev = np.sqrt(variance)

print(f"Var(X) = {variance:.3f}")   # 2.917
print(f"σ = {std_dev:.3f}")         # 1.708

## Verify with simulation
rolls = np.random.choice(outcomes, size=100000, p=probabilities)
print(f"\nSimulation (100k rolls):")
print(f"Mean: {rolls.mean():.3f}")        # ~3.5
print(f"Std: {rolls.std():.3f}")          # ~1.71
```

**⭐ In Machine Learning**
```python
## Model predictions as expectations
import numpy as np

## Regression: Predict expected value
## Given features, what's the expected price?

## Classification: Expected value of indicator
## P(y=1|x) is expectation of binary variable

## Example: Probabilistic predictions
predictions = np.array([0.7, 0.3, 0.9, 0.1])  # P(class=1)

## Expected number of class=1 predictions
expected_positives = predictions.sum()
print(f"Expected positives: {expected_positives}")  # 2.0

## Variance in predictions (uncertainty)
## High variance = Model is uncertain
## Low variance = Model is confident

confident_preds = np.array([0.99, 0.01, 0.98, 0.02])
uncertain_preds = np.array([0.6, 0.4, 0.55, 0.45])

print(f"Confident model variance: {confident_preds.var():.4f}")  # 0.2399
print(f"Uncertain model variance: {uncertain_preds.var():.4f}") # 0.0075
```

---


<a id="math-conditional-probability"></a>
## 20 · CONDITIONAL PROBABILITY

**💙 Probability Given Information**

```
P(A|B) = "Probability of A given B"

Formula:
P(A|B) = P(A AND B) / P(B)

Assuming P(B) > 0
```

**✅ Examples**
```python
## Card deck example
## P(King | Red card)

total_cards = 52
red_cards = 26
red_kings = 2  # King of hearts, King of diamonds

P_king_given_red = red_kings / red_cards
print(f"P(King|Red) = {P_king_given_red:.3f}")  # 0.077 (2/26)

## Compare to:
P_king = 4 / total_cards
print(f"P(King) = {P_king:.3f}")  # 0.077 (4/52)

## Information about color changes the probability!

## Weather example
## P(Rain tomorrow | Cloudy today)

P_rain = 0.1              # 10% chance of rain normally
P_cloudy = 0.3            # 30% chance of cloudy
P_cloudy_given_rain = 0.8 # 80% of rainy days are cloudy first

## P(Cloudy AND Rain)
P_rain_and_cloudy = P_cloudy_given_rain * P_rain

## P(Rain | Cloudy) = P(Cloudy AND Rain) / P(Cloudy)
P_rain_given_cloudy = P_rain_and_cloudy / P_cloudy

print(f"\nP(Rain) = {P_rain:.2%}")                        # 10%
print(f"P(Rain|Cloudy) = {P_rain_given_cloudy:.2%}")     # 26.67%

## Knowing it's cloudy increased rain probability!
```


<a id="math-independence"></a>
### 20.1 · Independence

```
Events A and B are independent if:
P(A|B) = P(A)

Knowing B doesn't change probability of A

Then: P(A AND B) = P(A) × P(B)
```

**💡 Independence vs Conditional**
```python
## Independent: Coin flips
## Flip 1 doesn't affect Flip 2
P_heads_flip1 = 0.5
P_heads_flip2 = 0.5
P_heads_flip2_given_flip1_heads = 0.5  # Still 0.5!

## NOT independent: Cards without replacement
## Drawing first card affects second
P_ace_first = 4/52      # 7.69%
P_ace_second = 4/52     # If independent

## But if first was ace:
P_ace_second_given_first_ace = 3/51  # 5.88% (lower!)

## They're dependent!
```

---


<a id="math-maximum-likelihood-estimation"></a>
## 21 · MAXIMUM LIKELIHOOD ESTIMATION

**⚠️ HOW WE TRAIN MANY ML MODELS!**

**💙 What is MLE?**
Find model parameters that make observed data most likely.

```
Given: Data
Find: Parameters θ that maximize P(Data|θ)

"What parameter values make our data most probable?"
```

```mermaid
graph TD
    A[Observed Data] --> B[Likelihood Function<br/>P(Data|θ)]
    B --> C[Find θ that<br/>maximizes likelihood]
    C --> D[Optimal Parameters!]
    
    style A fill:#bbdefb
    style B fill:#fff9c4
    style C fill:#c8e6c9
    style D fill:#ffd700
```

**✅ Simple Example: Coin Bias**
```python
import numpy as np
from scipy import stats

## We flip a coin 10 times: 7 heads, 3 tails
## What's the probability of heads (p)?

heads = 7
tails = 3
n = heads + tails

## Try different values of p
p_values = np.linspace(0, 1, 100)
likelihoods = []

for p in p_values:
    # Likelihood: P(7 heads in 10 flips | p)
    likelihood = stats.binom.pmf(heads, n, p)
    likelihoods.append(likelihood)

## Find maximum
best_p = p_values[np.argmax(likelihoods)]

plt.plot(p_values, likelihoods)
plt.axvline(best_p, color='r', linestyle='--', label=f'MLE: p={best_p:.2f}')
plt.xlabel('p (probability of heads)')
plt.ylabel('Likelihood')
plt.title('Maximum Likelihood Estimation')
plt.legend()
plt.show()

print(f"Maximum Likelihood Estimate: p = {best_p:.2f}")  # 0.70

## Analytical solution: p = heads / total = 7/10 = 0.7
analytical = heads / n
print(f"Analytical MLE: p = {analytical}")  # 0.7
```

**⭐ MLE for Linear Regression**
```python
import numpy as np
from scipy import stats

## Data: y = 2x + 1 + noise
np.random.seed(42)
X = np.array([1, 2, 3, 4, 5])
y_true = 2 * X + 1
y = y_true + np.random.normal(0, 0.5, size=len(X))  # Add noise

## Model: y = w*x + b, noise ~ N(0, σ²)
## Find w, b that maximize likelihood

## Grid search (simplified)
w_range = np.linspace(1.5, 2.5, 50)
b_range = np.linspace(0.5, 1.5, 50)

best_likelihood = -np.inf
best_w, best_b = 0, 0

for w in w_range:
    for b in b_range:
        predictions = w * X + b
        
        # Log-likelihood: Σ log P(y_i | w, b)
        # Assume Gaussian noise
        log_likelihood = np.sum(stats.norm.logpdf(y, predictions, 0.5))
        
        if log_likelihood > best_likelihood:
            best_likelihood = log_likelihood
            best_w, best_b = w, b

print(f"MLE estimates:")
print(f"w = {best_w:.3f} (true: 2.0)")
print(f"b = {best_b:.3f} (true: 1.0)")

## Plot
plt.scatter(X, y, label='Data')
plt.plot(X, y_true, 'g--', label='True line')
plt.plot(X, best_w * X + best_b, 'r-', label='MLE fit')
plt.legend()
plt.title('Maximum Likelihood Estimation')
plt.show()

## In practice, scikit-learn does this automatically!
from sklearn.linear_model import LinearRegression
model = LinearRegression()
model.fit(X.reshape(-1, 1), y)
print(f"\nsklearn: w={model.coef_[0]:.3f}, b={model.intercept_:.3f}")
```

**💎 Interview Question: MLE**

**Q: Explain Maximum Likelihood Estimation**

**Perfect Answer:**
"MLE finds model parameters that make observed data most probable.

Process:
1. Start with data: D = {x₁, x₂, ..., xₙ}
2. Have model with parameters: θ
3. Define likelihood: L(θ) = P(D|θ)
4. Find θ that maximizes L(θ)

In practice:
- Use log-likelihood (easier math, same result)
- Often equivalent to minimizing loss function

Examples in ML:

1. **Linear Regression**:
   - Assume Gaussian noise
   - MLE = Minimize squared error (MSE)

2. **Logistic Regression**:
   - Assume Bernoulli distribution
   - MLE = Minimize log loss (cross-entropy)

3. **Gaussian Naive Bayes**:
   - Estimate mean and variance per class
   - MLE gives sample mean and variance

Key insight: Training many ML models is finding parameters that maximize likelihood of seeing the training data!"

---


<a id="math-probability-in-ml---summary"></a>
## 22 · PROBABILITY IN ML - SUMMARY

**💙 Where You'll Use Probability**

```
Classification:
✅ Output probabilities, not just labels
✅ Logistic Regression → P(y=1|x)
✅ Softmax → P(class|x)

Naive Bayes:
✅ Direct application of Bayes' Theorem
✅ Text classification, spam detection

Uncertainty:
✅ Model confidence
✅ Prediction intervals
✅ Bayesian Neural Networks

Training:
✅ Maximum Likelihood Estimation
✅ Cross-entropy loss
✅ Probabilistic graphical models

Reinforcement Learning:
✅ Policy: P(action|state)
✅ Value functions: Expected rewards
✅ Exploration vs Exploitation
```

---

**Tags:** #probability #statistics #bayes-theorem #distributions #mle  
**Difficulty:** ⭐⭐⭐ Medium  
**Time to Master:** 1-2 weeks  
**Last Updated:** 2026-11-11


<a id="math-linear-algebra---the-language-of-ml"></a>
## 23 · LINEAR ALGEBRA - The Language of ML

**⭐ MOST IMPORTANT MATH FOR ML!**
40% of ML math is Linear Algebra. Master this and you'll understand most of ML!

**Time to Complete:** 2 weeks  
**Difficulty:** ⭐⭐⭐ Medium  
**Interview Weight:** ⭐⭐⭐⭐ CRITICAL!

---


<a id="math-linear-algebra-roadmap"></a>
## 24 · LINEAR ALGEBRA ROADMAP

```mermaid
graph LR
    A[🎓 Vectors] --> B[Matrices]
    B --> C[Operations]
    C --> D[Dot Product]
    D --> E[Matrix Mult]
    E --> F[Eigenvalues]
    F --> G[SVD]
    G --> H[🎯 ML Ready!]
    
    style A fill:#e1f5fe
    style D fill:#fff9c4
    style E fill:#ffd700
    style H fill:#4caf50
```

---


<a id="math-vectors"></a>
## 25 · VECTORS

**💙 What is a Vector?**
A vector is an ordered list of numbers. In ML, vectors represent data points!


<a id="math-visual-understanding-2"></a>
### 25.1 · Visual Understanding

```
2D Vector (in space):        Vector as Numbers:
     y
     ↑                        v = [3, 4]
   4 |   ● (3,4)
     |  ↗                     Position: x=3, y=4
   3 | ↗                      Magnitude: 5
   2 |↗                       Direction: ↗
   1 |
     └─────────→ x
       1 2 3 4

3D Vector:                   n-Dimensional Vector:
     z
     ↑                        v = [v₁, v₂, v₃, ..., vₙ]
    /|
   / |● (2,3,4)              Used in ML for:
  /  |                       - High-dimensional data
 /   |                       - Feature vectors
└────┼───→ y                 - Embeddings
     |
     ↓ x
```


<a id="math-vectors-in-machine-learning"></a>
### 25.2 · Vectors in Machine Learning

```mermaid
graph TD
    A[Vectors in ML] --> B[Data Points]
    A --> C[Features]
    A --> D[Embeddings]
    A --> E[Parameters]
    
    B --> F[One row in dataset<br/>Customer: age, income, score]
    C --> G[Column of features<br/>All ages]
    D --> H[Word/Image representation<br/>300-dim vector]
    E --> I[Model weights<br/>Learned parameters]
    
    style A fill:#bbdefb
```


<a id="math-real-world-examples"></a>
### 25.3 · Real-World Examples

**✅ Vectors Everywhere**

```
House as Vector:
v = [bedrooms, sq_ft, price, location_code]
v = [3, 1500, 300000, 5]

Customer as Vector:
v = [age, income, credit_score, years_customer]
v = [25, 50000, 720, 2]

Image as Vector:
28×28 grayscale image → Flatten to 784-dim vector
Each pixel (0-255) becomes one dimension

Word Embedding:
"king" → [0.2, -0.1, 0.5, ..., 0.3]  (300 dimensions)
Captures meaning in numbers!
```


<a id="math-vector-magnitude-length"></a>
### 25.4 · Vector Magnitude (Length)

```
Magnitude = Distance from origin

2D Example:
v = [3, 4]

Visual:
     y
   4 |   ● (3,4)
     |  ↗|
   3 | ↗ |
   2 |↗  | 4
   1 |   |
     └───┴───→ x
       3

Magnitude = √(3² + 4²) = √(9 + 16) = √25 = 5

Formula: ||v|| = √(v₁² + v₂² + ... + vₙ²)

ML Use:
- Distance between points
- Vector length/strength
- Normalization
```


<a id="math-unit-vector-normalization"></a>
### 25.5 · Unit Vector (Normalization)

```
Unit Vector = Vector with length 1

Original: v = [3, 4]
Magnitude: ||v|| = 5

Unit vector: v̂ = v / ||v||
v̂ = [3/5, 4/5] = [0.6, 0.8]

Check: √(0.6² + 0.8²) = √(0.36 + 0.64) = √1 = 1 ✓

ML Use:
- Feature normalization
- Direction only (ignore magnitude)
- Cosine similarity calculations
```

---


<a id="math-matrices"></a>
## 26 · MATRICES

**💙 What is a Matrix?**
A matrix is a 2D grid of numbers. In ML, matrices represent entire datasets!


<a id="math-visual-understanding-3"></a>
### 26.1 · Visual Understanding

```
Matrix A (3×3):

     Column 0  Column 1  Column 2
    ┌─────────┬─────────┬─────────┐
Row 0│    1    │    2    │    3    │
Row 1│    4    │    5    │    6    │
Row 2│    7    │    8    │    9    │
    └─────────┴─────────┴─────────┘

Shape: 3 rows × 3 columns = (3, 3)

Dataset as Matrix (100 samples, 5 features):

      age  income  score  exp  location
    ┌─────┬───────┬───────┬────┬─────────┐
  0 │ 25  │ 50000 │ 720   │ 2  │ 1       │
  1 │ 30  │ 60000 │ 750   │ 5  │ 2       │
  2 │ 35  │ 55000 │ 680   │ 3  │ 1       │
 ... 
 99 │ 28  │ 52000 │ 700   │ 4  │ 3       │
    └─────┴───────┴───────┴────┴─────────┘

Shape: (100, 5)
100 samples (rows)
5 features (columns)
```


<a id="math-matrix-representations"></a>
### 26.2 · Matrix Representations

```mermaid
graph TD
    A[Matrix Uses] --> B[Dataset]
    A --> C[Images]
    A --> D[Weights]
    A --> E[Transformations]
    
    B --> F[Rows = samples<br/>Cols = features]
    C --> G[28×28 = 784 pixels<br/>Height × Width]
    D --> H[Neural network weights<br/>784 inputs × 128 hidden]
    E --> I[Rotate, scale, shift<br/>Linear transformations]
    
    style A fill:#bbdefb
```


<a id="math-matrix-dimensions-matter"></a>
### 26.3 · Matrix Dimensions Matter

```
Shape notation: (rows, columns)

Small matrix (3×2):
┌───┬───┐
│ 1 │ 2 │
│ 3 │ 4 │
│ 5 │ 6 │
└───┴───┘
3 rows, 2 columns

Tall matrix: More rows than columns
Wide matrix: More columns than rows
Square matrix: Rows = Columns

ML Example:
Training data (1000 samples, 50 features):
Shape: (1000, 50)
- 1000 rows (one per customer)
- 50 columns (one per feature)
```

---


<a id="math-vector-operations"></a>
## 27 · VECTOR OPERATIONS

**💙 Operating on Vectors**


<a id="math-vector-addition"></a>
### 27.1 · Vector Addition

```
Visual:
  v₁ = [2, 1]     v₂ = [1, 2]
  
     y                  y
     |                  |
   1 |  ● v₁          2 |    ● v₂
     | ↗                |   ↗
     └────→ x           └────→ x
       2                  1

Add them:
v₁ + v₂ = [2+1, 1+2] = [3, 3]

     y
     |
   3 |      ● (3,3)
     |     ↗
   2 |    ↗
   1 |   ↗
     └────────→ x
       1 2 3

Rule: Add component-wise
ML Use: Combining features, gradient updates
```


<a id="math-vector-subtraction"></a>
### 27.2 · Vector Subtraction

```
v₁ - v₂ = [2-1, 1-2] = [1, -1]

Geometric: Vector FROM v₂ TO v₁

     y
     |
   2 |● v₁
     | ↘ difference
   1 |  ●──→
     |  v₂
     └────→ x

ML Use: 
- Distance between points
- Error/residual calculation
- Gradient descent direction
```


<a id="math-scalar-multiplication"></a>
### 27.3 · Scalar Multiplication

```
Scalar = Regular number
Vector = List of numbers

Multiply vector by scalar:
2 × [1, 2, 3] = [2, 4, 6]

Visual (2D):
v = [2, 1]
2v = [4, 2]  (twice as long, same direction)
0.5v = [1, 0.5]  (half as long, same direction)
-v = [-2, -1]  (opposite direction)

     y
     |
   2 |    ●─── 2v
     |   ↗
   1 |  ● v
     | ↗
     └────────→ x
       2  4

ML Use: Learning rate scaling, weight updates
```

---


<a id="math-dot-product"></a>
## 28 · DOT PRODUCT

**💙 Most Important Vector Operation!**


<a id="math-what-is-dot-product"></a>
### 28.1 · What is Dot Product?

```
Dot Product: Multiply corresponding elements and sum

v₁ · v₂ = (v₁[0] × v₂[0]) + (v₁[1] × v₂[1]) + ...

Example:
v₁ = [1, 2, 3]
v₂ = [4, 5, 6]

v₁ · v₂ = (1×4) + (2×5) + (3×6)
        = 4 + 10 + 18
        = 32

Result: Single number (scalar)
```


<a id="math-geometric-interpretation"></a>
### 28.2 · Geometric Interpretation

```mermaid
graph TD
    A[Dot Product] --> B[Measures]
    
    B --> C[Similarity]
    B --> D[Projection]
    B --> E[Angle]
    
    C --> F[Large positive:<br/>Same direction]
    C --> G[Zero:<br/>Perpendicular]
    C --> H[Large negative:<br/>Opposite direction]
    
    style A fill:#ffd700
```


<a id="math-visual-understanding-4"></a>
### 28.3 · Visual Understanding

```
v₁ · v₂ = ||v₁|| × ||v₂|| × cos(θ)

Where θ = angle between vectors

Same direction (θ = 0°):
v₁ ───→
v₂ ───→
cos(0°) = 1 → Large positive dot product

Perpendicular (θ = 90°):
v₁ ───→
v₂ 
  ↑
cos(90°) = 0 → Dot product = 0

Opposite direction (θ = 180°):
v₁ ───→
v₂ ←───
cos(180°) = -1 → Large negative dot product
```


<a id="math-dot-product-applications"></a>
### 28.4 · Dot Product Applications

**⭐ Critical for ML!**

```
1. Similarity Measurement:
   - Recommendation systems
   - Document similarity
   - Face recognition

   Example: Movie ratings
   User A: [5, 4, 1, 2]  (Action, Comedy, Drama, Horror)
   User B: [5, 5, 1, 1]
   
   Dot product: (5×5)+(4×5)+(1×1)+(2×1) = 25+20+1+2 = 48
   → Large positive → Similar taste!

2. Neural Networks:
   Every neuron computes dot product
   
   Input: [x₁, x₂, x₃]
   Weights: [w₁, w₂, w₃]
   
   Output: x · w = x₁w₁ + x₂w₂ + x₃w₃

3. Linear Regression:
   Prediction = X · β (features dot weights)

4. Cosine Similarity:
   cos(θ) = (v₁ · v₂) / (||v₁|| × ||v₂||)
   Range: -1 (opposite) to +1 (identical)
```

---


<a id="math-matrix-multiplication"></a>
## 29 · MATRIX MULTIPLICATION

**💙 The Heart of Neural Networks**


<a id="math-matrix-multiplication-rules"></a>
### 29.1 · Matrix Multiplication Rules

```
Matrix A (m×n) × Matrix B (n×p) = Matrix C (m×p)

Key Rule: Inner dimensions must match!

Valid:
(2×3) × (3×4) = (2×4) ✓
(100×50) × (50×10) = (100×10) ✓

Invalid:
(2×3) × (2×4) = ERROR ✗
(3×4) × (2×5) = ERROR ✗
```


<a id="math-how-it-works"></a>
### 29.2 · How It Works

```
A (2×3)  ×  B (3×2)  =  C (2×2)

A = [1 2 3]     B = [7 8]      C = [? ?]
    [4 5 6]         [9 10]         [? ?]
                    [11 12]

Step 1: First row of A · First column of B
[1, 2, 3] · [7, 9, 11] = (1×7)+(2×9)+(3×11) = 7+18+33 = 58

Step 2: First row of A · Second column of B
[1, 2, 3] · [8, 10, 12] = (1×8)+(2×10)+(3×12) = 8+20+36 = 64

Step 3: Second row of A · First column of B
[4, 5, 6] · [7, 9, 11] = (4×7)+(5×9)+(6×11) = 28+45+66 = 139

Step 4: Second row of A · Second column of B
[4, 5, 6] · [8, 10, 12] = (4×8)+(5×10)+(6×12) = 32+50+72 = 154

Result:
C = [58  64]
    [139 154]
```


<a id="math-matrix-multiplication-visual"></a>
### 29.3 · Matrix Multiplication Visual

```mermaid
graph LR
    A[Input<br/>m×n] --> B[Weights<br/>n×p]
    B --> C[Output<br/>m×p]
    
    D[Example:<br/>100 samples<br/>50 features] --> E[Neural Layer<br/>50 inputs<br/>128 neurons]
    E --> F[Output:<br/>100 samples<br/>128 activations]
    
    style B fill:#ffd700
    style E fill:#ffd700
```


<a id="math-neural-network-example"></a>
### 29.4 · Neural Network Example

**⭐ This is how neural networks work!**

```
Forward Pass in Neural Network:

Input Layer (3 features):
X = [x₁, x₂, x₃]

Hidden Layer (4 neurons):
W = [w₁₁  w₁₂  w₁₃  w₁₄]
    [w₂₁  w₂₂  w₂₃  w₂₄]
    [w₃₁  w₃₂  w₃₃  w₃₄]

Output = X × W
Shape: (1×3) × (3×4) = (1×4)

Result: [h₁, h₂, h₃, h₄]  (4 hidden neurons activated)

Batch Processing (100 samples):
X: (100×3)  samples × features
W: (3×4)    features × neurons
Output: (100×4)  samples × neurons

One matrix multiplication processes entire batch!
```

---


<a id="math-matrix-inverse"></a>
## 30 · MATRIX INVERSE

**💙 Solving Equations**


<a id="math-inverse-concept"></a>
### 30.1 · Inverse Concept

```
Matrix inverse A⁻¹ "undoes" matrix A

A × A⁻¹ = I  (Identity matrix)

Identity Matrix I:
[1 0 0]
[0 1 0]
[0 0 1]

Like multiplying by 1 (does nothing)
```


<a id="math-when-inverse-exists"></a>
### 30.2 · When Inverse Exists

```mermaid
graph TD
    A[Matrix A] --> B{Square matrix?<br/>n×n}
    B -->|No| C[❌ No inverse]
    B -->|Yes| D{Determinant ≠ 0?}
    D -->|No| E[❌ Singular matrix<br/>No inverse]
    D -->|Yes| F[✅ Invertible!]
    
    style F fill:#c8e6c9
    style C fill:#ffcdd2
    style E fill:#ffcdd2
```


<a id="math-solving-linear-equations"></a>
### 30.3 · Solving Linear Equations

```
System of equations:
2x + 3y = 8
4x + 7y = 18

Matrix form: Ax = b
[2 3] [x]   [8]
[4 7] [y] = [18]

Solution: x = A⁻¹b

If A⁻¹ exists:
[x]     [2 3]⁻¹  [8]
[y] =   [4 7]    [18]

Compute A⁻¹ and multiply by b to get x, y
```


<a id="math-ml-applications"></a>
### 30.4 · ML Applications

**💡 Where Used**

```
1. Linear Regression (Closed Form):
   Normal Equation: β = (XᵀX)⁻¹Xᵀy
   
   Solves: min ||Xβ - y||²
   Finds optimal weights directly!

2. Covariance Matrix:
   Used in PCA, Gaussian processes
   Σ⁻¹ (inverse covariance) for Mahalanobis distance

3. Kalman Filters:
   State estimation in robotics, tracking

Note: 
- Computing inverse is expensive O(n³)
- For large matrices, use iterative methods
- Gradient descent often preferred over inverse
```

---


<a id="math-eigenvalues--eigenvectors"></a>
## 31 · EIGENVALUES & EIGENVECTORS

**💙 Special Vectors for Transformations**


<a id="math-what-are-eigenvectors"></a>
### 31.1 · What are Eigenvectors?

```
Eigenvector: Vector that doesn't change direction when transformed

A × v = λ × v

Where:
- A = transformation matrix
- v = eigenvector
- λ = eigenvalue (scaling factor)

Visual:
Most vectors change direction:
v ──→ Av  (rotated + scaled)

Eigenvector keeps direction:
v ──→ λv  (only scaled!)
```


<a id="math-visual-interpretation"></a>
### 31.2 · Visual Interpretation

```
Imagine stretching a rubber sheet:

Original:         After transformation:
    |                 /  /
    |                /  /
────┼────         ────────
    |               /  /
    |              /  /

Eigenvector 1: Horizontal (unchanged direction)
Eigenvector 2: Vertical (unchanged direction)

Everything else: Direction changes!
```


<a id="math-pca-connection"></a>
### 31.3 · PCA Connection

```mermaid
graph TD
    A[PCA Process] --> B[Compute Covariance Matrix]
    B --> C[Find Eigenvalues/Eigenvectors]
    C --> D[Sort by Eigenvalue Size]
    D --> E[Top K Eigenvectors]
    E --> F[New Feature Space]
    
    C --> G[Eigenvectors:<br/>Principal Components<br/>Directions of max variance]
    C --> H[Eigenvalues:<br/>Importance<br/>Variance explained]
    
    style C fill:#ffd700
```


<a id="math-real-world-example"></a>
### 31.4 · Real-World Example

**✅ PCA for Dimensionality Reduction**

```
Original Data: 1000 features
Too many! Need to reduce.

PCA Steps:
1. Compute covariance matrix (1000×1000)
2. Find eigenvalues/eigenvectors
3. Sort eigenvalues (largest first)
4. Top 50 eigenvalues explain 95% of variance
5. Keep top 50 eigenvectors as new features

Result: 1000 → 50 features (95% info retained!)

Why it works:
Eigenvectors point in directions of maximum variance
These directions contain most information
```


<a id="math-applications"></a>
### 31.5 · Applications

```
1. PCA (Principal Component Analysis):
   - Dimensionality reduction
   - Feature extraction
   - Data visualization

2. PageRank:
   - Google's original algorithm
   - Eigenvector of web graph
   - Importance = eigenvalue

3. Spectral Clustering:
   - Graph partitioning
   - Community detection

4. Stability Analysis:
   - Dynamical systems
   - Control theory
```

---


<a id="math-svd-singular-value-decomposition"></a>
## 32 · SVD (Singular Value Decomposition)

**💙 The Ultimate Matrix Factorization**


<a id="math-what-is-svd"></a>
### 32.1 · What is SVD?

```
Any matrix A can be decomposed:
A = U × Σ × Vᵀ

Where:
- U: Left singular vectors (m×m)
- Σ: Singular values (m×n, diagonal)
- Vᵀ: Right singular vectors (n×n)

Think: Breaking matrix into simpler parts
```


<a id="math-svd-visualization"></a>
### 32.2 · SVD Visualization

```
Original Matrix A (m×n):
┌─────────────┐
│             │
│      A      │  m rows
│             │
└─────────────┘
   n columns

Decompose:
┌────┐   ┌────────┐   ┌──────┐
│    │   │        │   │      │
│ U  │ × │   Σ    │ × │  Vᵀ  │
│    │   │        │   │      │
└────┘   └────────┘   └──────┘
 m×m       m×n          n×n

Σ = Diagonal matrix of singular values:
[σ₁  0   0   0]
[0   σ₂  0   0]
[0   0   σ₃  0]

Where: σ₁ ≥ σ₂ ≥ σ₃ ≥ ... ≥ 0
```


<a id="math-truncated-svd"></a>
### 32.3 · Truncated SVD

```mermaid
graph TD
    A[Full SVD] --> B[Keep top k<br/>singular values]
    B --> C[Truncated SVD]
    
    D[Original:<br/>1000×5000 matrix] --> E[Top 50 components]
    E --> F[Compressed:<br/>~99% smaller]
    
    style C fill:#c8e6c9
    style F fill:#c8e6c9
```


<a id="math-recommendation-system-example"></a>
### 32.4 · Recommendation System Example

**⭐ Netflix-style Recommendations**

```
User-Movie Rating Matrix:
         Movie1  Movie2  Movie3  ...  Movie1000
User1      5       ?       3           ?
User2      ?       4       ?           5
User3      3       ?       ?           4
...
User10000  ?       5       ?           ?

Problem: Lots of missing ratings (?)

SVD Solution:
1. Decompose: A = U × Σ × Vᵀ
2. Keep top 20 singular values (latent factors)
3. Reconstruct: A_approx = U₂₀ × Σ₂₀ × V₂₀ᵀ
4. A_approx has predictions for all ?

Latent factors represent:
- User preferences (U)
- Movie characteristics (V)
- Importance (Σ)

Example latent factors:
Factor 1: Action vs Drama
Factor 2: New vs Old
Factor 3: Hollywood vs Independent
```


<a id="math-svd-applications"></a>
### 32.5 · SVD Applications

```
1. Recommendation Systems:
   - Netflix movie recommendations
   - Amazon product recommendations
   - Collaborative filtering

2. Image Compression:
   - Keep top k singular values
   - Reduces storage 10-100x
   - Minimal quality loss

3. Noise Reduction:
   - Small singular values = noise
   - Remove them
   - Signal remains

4. Latent Semantic Analysis:
   - Document similarity
   - Topic modeling
   - Search engines

5. Pseudo-Inverse:
   - When matrix not invertible
   - Use SVD to compute pseudo-inverse
   - Solve least squares problems
```

---


<a id="math-how-neural-networks-learn"></a>
## 33 · How Neural Networks Learn

**⭐ THE ENGINE OF MACHINE LEARNING!**
Calculus is HOW neural networks learn! No calculus = No deep learning!

**Time to Complete:** 1-2 weeks  
**Difficulty:** ⭐⭐⭐ Medium  
**Interview Weight:** ⭐⭐⭐ CRITICAL for ML Engineer roles!

---


<a id="math-derivatives"></a>
## 34 · DERIVATIVES

**💙 What is a Derivative?**
The derivative measures **rate of change**. How much does output change when input changes slightly?


<a id="math-visual-understanding-5"></a>
### 34.1 · Visual Understanding

```
Function f(x) = x²

    f(x)
     ↑
  9  |         ●  ← (3, 9)
     |        /
  4  |      ●    ← (2, 4)
     |     /
  1  |   ●       ← (1, 1)
     |  /
  0  |●          ← (0, 0)
     └─────────→ x
       0 1 2 3

Derivative f'(x) = 2x
At x=2: f'(2) = 4 ← Slope at that point!
```

**✅ Computing Derivatives**
```python
import numpy as np
import matplotlib.pyplot as plt

## Function: f(x) = x²
def f(x):
    return x**2

## Derivative: f'(x) = 2x
def f_prime(x):
    return 2*x

## At x=2:
x = 2
print(f"f({x}) = {f(x)}")           # f(2) = 4
print(f"f'({x}) = {f_prime(x)}")    # f'(2) = 4 (slope)

## Numerical derivative (approximation)
h = 0.0001  # Small change
numerical_derivative = (f(x + h) - f(x)) / h
print(f"Numerical: {numerical_derivative:.4f}")  # ~4.0
```

**💡 Common Derivatives to Know**
```
Power Rule:
f(x) = x^n  →  f'(x) = n·x^(n-1)

Examples:
f(x) = x²    →  f'(x) = 2x
f(x) = x³    →  f'(x) = 3x²
f(x) = x⁴    →  f'(x) = 4x³

Constant:
f(x) = 5     →  f'(x) = 0

Linear:
f(x) = 3x    →  f'(x) = 3

Exponential:
f(x) = e^x   →  f'(x) = e^x

Logarithm:
f(x) = ln(x) →  f'(x) = 1/x

Trigonometric:
f(x) = sin(x) →  f'(x) = cos(x)
f(x) = cos(x) →  f'(x) = -sin(x)
```

**⭐ Why Derivatives Matter in ML**
```python
## Loss function: How wrong is our prediction?
def loss(prediction, actual):
    return (prediction - actual)**2

## Derivative tells us: 
## "If I change prediction slightly, how much does loss change?"
def loss_derivative(prediction, actual):
    return 2 * (prediction - actual)

## Example:
prediction = 5
actual = 10

current_loss = loss(prediction, actual)
gradient = loss_derivative(prediction, actual)

print(f"Loss: {current_loss}")        # 25
print(f"Gradient: {gradient}")        # -10

## Gradient is negative → Increase prediction to reduce loss!
```

---


<a id="math-chain-rule"></a>
## 35 · CHAIN RULE

**⚠️ THE MOST IMPORTANT RULE FOR DEEP LEARNING!**

**💙 What is Chain Rule?**
When functions are nested (composed), chain rule helps find the derivative!


<a id="math-the-rule"></a>
### 35.1 · The Rule

```
If y = f(g(x)), then:

dy/dx = (dy/dg) × (dg/dx)

Outer derivative × Inner derivative
```

**✅ Simple Example**
```python
## Function: y = (2x + 1)³
## This is f(g(x)) where:
##   g(x) = 2x + 1
##   f(g) = g³

def y(x):
    return (2*x + 1)**3

## Using chain rule:
## dy/dx = 3·(2x+1)² · 2 = 6·(2x+1)²
def dy_dx(x):
    return 6 * (2*x + 1)**2

x = 1
print(f"y({x}) = {y(x)}")           # 27
print(f"dy/dx({x}) = {dy_dx(x)}")   # 54
```

**⭐ Chain Rule in Neural Networks**
```python
## Simple neural network: 2 layers
## Input → Hidden → Output

import numpy as np

def sigmoid(x):
    return 1 / (1 + np.exp(-x))

def sigmoid_derivative(x):
    s = sigmoid(x)
    return s * (1 - s)

## Forward pass
x = 2.0                          # Input
w1 = 0.5                         # Weight 1
w2 = 0.3                         # Weight 2

## Layer 1
z1 = x * w1                      # 1.0
a1 = sigmoid(z1)                 # 0.731

## Layer 2
z2 = a1 * w2                     # 0.219
a2 = sigmoid(z2)                 # 0.555 (final output)

## Backward pass (Chain Rule!)
## Want: dL/dw1 (how loss changes with w1)

## Suppose dL/da2 = -0.445 (from loss function)

## Chain rule: dL/dw1 = dL/da2 × da2/dz2 × dz2/da1 × da1/dz1 × dz1/dw1

dL_da2 = -0.445
da2_dz2 = sigmoid_derivative(z2)     # 0.247
dz2_da1 = w2                         # 0.3
da1_dz1 = sigmoid_derivative(z1)     # 0.197
dz1_dw1 = x                          # 2.0

## Full chain
dL_dw1 = dL_da2 * da2_dz2 * dz2_da1 * da1_dz1 * dz1_dw1
print(f"Gradient for w1: {dL_dw1:.6f}")  # -0.013

## This is backpropagation using chain rule!
```

**💎 Interview Question: Chain Rule**

**Q: Explain how chain rule is used in backpropagation**

**Perfect Answer:**
"Chain rule allows us to compute gradients through nested functions. In neural networks, each layer is a function composition:

Output = f₃(f₂(f₁(x)))

To update weights, we need ∂Loss/∂weights. Chain rule gives us:

∂Loss/∂w₁ = (∂Loss/∂output) × (∂output/∂f₃) × (∂f₃/∂f₂) × (∂f₂/∂w₁)

This is backpropagation - computing gradients backward through layers by multiplying local gradients (chain rule).

Example: 3-layer network
- Forward: x → layer1 → layer2 → layer3 → output
- Backward: Use chain rule to propagate gradient back

Each layer computes its local gradient, then multiplies with gradient from next layer."

---


<a id="math-partial-derivatives"></a>
## 36 · PARTIAL DERIVATIVES

**💙 What are Partial Derivatives?**
For functions with multiple inputs, partial derivatives show change w.r.t. ONE variable while holding others constant.


<a id="math-visual-understanding-6"></a>
### 36.1 · Visual Understanding

```
Function: f(x, y) = x² + y²

         z
         ↑
        /|
       / |
      /  |
     /   |
    ●────●─→ y
   /
  /
 ↓
x

∂f/∂x = 2x  ← Change along x-axis (y fixed)
∂f/∂y = 2y  ← Change along y-axis (x fixed)
```

**✅ Computing Partial Derivatives**
```python
import numpy as np

## Function: f(x, y) = x² + 3xy + y²
def f(x, y):
    return x**2 + 3*x*y + y**2

## Partial derivative w.r.t. x (treat y as constant)
## ∂f/∂x = 2x + 3y
def df_dx(x, y):
    return 2*x + 3*y

## Partial derivative w.r.t. y (treat x as constant)
## ∂f/∂y = 3x + 2y
def df_dy(x, y):
    return 3*x + 2*y

## At point (1, 2):
x, y = 1, 2
print(f"f({x}, {y}) = {f(x, y)}")           # 11
print(f"∂f/∂x = {df_dx(x, y)}")             # 8
print(f"∂f/∂y = {df_dy(x, y)}")             # 7

## Numerical verification
h = 0.0001
numerical_dx = (f(x+h, y) - f(x, y)) / h    # ~8.0
numerical_dy = (f(x, y+h) - f(x, y)) / h    # ~7.0
```

**⭐ In Machine Learning**
```python
## Loss function with multiple parameters
## L(w₁, w₂, b) = prediction error

def loss(w1, w2, b, x, y_true):
    # Simple linear model: y = w1*x1 + w2*x2 + b
    prediction = w1*x[0] + w2*x[1] + b
    return (prediction - y_true)**2

## We need partial derivatives w.r.t. each parameter!
## ∂L/∂w₁, ∂L/∂w₂, ∂L/∂b

def grad_w1(w1, w2, b, x, y_true):
    pred = w1*x[0] + w2*x[1] + b
    return 2 * (pred - y_true) * x[0]

def grad_w2(w1, w2, b, x, y_true):
    pred = w1*x[0] + w2*x[1] + b
    return 2 * (pred - y_true) * x[1]

def grad_b(w1, w2, b, x, y_true):
    pred = w1*x[0] + w2*x[1] + b
    return 2 * (pred - y_true)

## Example
w1, w2, b = 0.5, 0.3, 0.1
x = np.array([1.0, 2.0])
y_true = 5.0

print(f"Loss: {loss(w1, w2, b, x, y_true):.4f}")
print(f"∂L/∂w₁: {grad_w1(w1, w2, b, x, y_true):.4f}")
print(f"∂L/∂w₂: {grad_w2(w1, w2, b, x, y_true):.4f}")
print(f"∂L/∂b: {grad_b(w1, w2, b, x, y_true):.4f}")
```

---


<a id="math-gradients"></a>
## 37 · GRADIENTS

**💙 What is a Gradient?**
The gradient is a vector of all partial derivatives. It points in the direction of steepest ascent!

```mermaid
graph TD
    A[Gradient Vector] --> B[Direction]
    A --> C[Magnitude]
    
    B --> D[Points uphill<br/>Steepest ascent]
    C --> E[How steep<br/>Rate of change]
    
    style A fill:#bbdefb
    style B fill:#c8e6c9
    style C fill:#fff9c4
```


<a id="math-visual-understanding-7"></a>
### 37.1 · Visual Understanding

```
Mountain (Loss Surface):

         High Loss
            ↑
           /|\
          / | \
         /  |  \
        /   |   \
       /  ∇Loss  \  ← Gradient points uphill
      /     ↑     \
     /      |      \
    /       ●       \   ← Current position
   /    Go down!    \
  /_________________\
      Low Loss

We want to go DOWN → Move opposite to gradient!
```

**✅ Computing Gradients**
```python
import numpy as np

## Function: f(x, y) = x² + y²
def f(x, y):
    return x**2 + y**2

## Gradient: ∇f = [∂f/∂x, ∂f/∂y]
def gradient(x, y):
    df_dx = 2*x
    df_dy = 2*y
    return np.array([df_dx, df_dy])

## At point (3, 4):
x, y = 3, 4
grad = gradient(x, y)

print(f"Position: ({x}, {y})")
print(f"Function value: {f(x, y)}")      # 25
print(f"Gradient: {grad}")                 # [6, 8]
print(f"Gradient magnitude: {np.linalg.norm(grad):.2f}")  # 10.0

## Gradient points to (6, 8) - direction of steepest increase
## To minimize, go opposite direction: (-6, -8)
```

**⭐ Gradient for Neural Networks**
```python
## Neural network with multiple weights
## Need gradient of loss w.r.t. all weights

import numpy as np

def sigmoid(x):
    return 1 / (1 + np.exp(-x))

def loss(y_pred, y_true):
    return (y_pred - y_true)**2

## Network weights
W1 = np.array([[0.1, 0.2],
               [0.3, 0.4]])  # 2x2
W2 = np.array([[0.5],
               [0.6]])        # 2x1

## Input
x = np.array([[1], [2]])      # 2x1
y_true = 1.0

## Forward pass
z1 = W1.T @ x                 # Hidden layer
a1 = sigmoid(z1)
z2 = W2.T @ a1                # Output layer
y_pred = sigmoid(z2)

L = loss(y_pred, y_true)
print(f"Loss: {L[0,0]:.4f}")

## Backward pass - compute gradient for each weight
## This is what automatic differentiation does!
## In practice, frameworks like PyTorch/TensorFlow do this
```

---


<a id="math-gradient-descent"></a>
## 38 · GRADIENT DESCENT

**⚠️ THE ALGORITHM THAT TRAINS ALL NEURAL NETWORKS!**

**💙 What is Gradient Descent?**
An optimization algorithm that iteratively moves toward the minimum of a function.

```mermaid
graph TD
    A[Start: Random weights] --> B[Calculate Loss]
    B --> C[Compute Gradient]
    C --> D[Update weights:<br/>w = w - lr × gradient]
    D --> E{Loss small<br/>enough?}
    E -->|No| B
    E -->|Yes| F[Done!<br/>Optimal weights]
    
    style A fill:#e1f5fe
    style C fill:#fff9c4
    style D fill:#c8e6c9
    style F fill:#ffd700
```


<a id="math-the-algorithm"></a>
### 38.1 · The Algorithm

```
1. Initialize weights randomly
2. Repeat until convergence:
   a. Calculate loss
   b. Compute gradient ∇L
   c. Update: w = w - learning_rate × ∇L
3. Done!

Key insight: Gradient points uphill, 
            we go downhill (negative gradient)
```

**✅ Simple Example: Finding Minimum**
```python
import numpy as np
import matplotlib.pyplot as plt

## Function: f(x) = (x - 3)²
## Minimum at x = 3
def f(x):
    return (x - 3)**2

## Derivative: f'(x) = 2(x - 3)
def gradient(x):
    return 2 * (x - 3)

## Gradient Descent
x = 0.0                # Starting point
learning_rate = 0.1
history = [x]

print("Iteration | x | f(x) | gradient")
print("-" * 40)

for i in range(20):
    grad = gradient(x)
    x = x - learning_rate * grad  # Update step!
    history.append(x)
    
    if i % 5 == 0:
        print(f"{i:9d} | {x:.4f} | {f(x):.4f} | {grad:.4f}")

print(f"\nFinal x: {x:.4f} (True minimum: 3.0)")
print(f"Final f(x): {f(x):.6f}")

## Plot convergence
plt.plot(history)
plt.xlabel('Iteration')
plt.ylabel('x value')
plt.title('Gradient Descent Convergence')
plt.axhline(y=3, color='r', linestyle='--', label='True minimum')
plt.legend()
plt.show()
```

**⭐ Training a Simple Model**
```python
import numpy as np

## Linear regression: y = wx + b
## Find w and b that minimize error

## Training data
X = np.array([1, 2, 3, 4, 5])
y = np.array([2, 4, 6, 8, 10])  # Perfect: y = 2x

## Initialize parameters
w = 0.0
b = 0.0
learning_rate = 0.01
epochs = 100

print("Epoch | w | b | Loss")
print("-" * 30)

for epoch in range(epochs):
    # Forward pass
    predictions = w * X + b
    
    # Loss (MSE)
    loss = np.mean((predictions - y)**2)
    
    # Gradients
    grad_w = np.mean(2 * (predictions - y) * X)
    grad_b = np.mean(2 * (predictions - y))
    
    # Update parameters
    w = w - learning_rate * grad_w
    b = b - learning_rate * grad_b
    
    if epoch % 20 == 0:
        print(f"{epoch:5d} | {w:.3f} | {b:.3f} | {loss:.4f}")

print(f"\nFinal: w={w:.4f}, b={b:.4f}")
print("True: w=2.0000, b=0.0000")
print("Perfect fit! 🎯")
```

**⚠️ Learning Rate is Critical!**
```python
## Too large → Diverges
## Too small → Very slow
## Just right → Converges fast

            Learning Rate Effect

Too Large (lr=1.0):          Too Small (lr=0.001):
    Loss                         Loss
     ↑                            ↑
     |    ●                       |
     |  ●   ●                     |●
     |●       ●                   ||●
     |         ●  Explodes!       |||●  Very slow...
     └────────────→               |||| (takes forever)
        Iterations                ||||
                                  └────────────→
                                     Iterations

Just Right (lr=0.1):
    Loss
     ↑
     |●
     | ●
     |  ●
     |    ●●●  Smooth!
     └────────────→
        Iterations
```

---


<a id="math-backpropagation"></a>
## 39 · BACKPROPAGATION

**⚠️ HOW NEURAL NETWORKS LEARN!**

**💙 What is Backpropagation?**
Backpropagation = Gradient descent + Chain rule

It efficiently computes gradients for all weights in a neural network.


<a id="math-the-process"></a>
### 39.1 · The Process

```mermaid
graph LR
    A[Forward Pass] --> B[Compute Loss]
    B --> C[Backward Pass]
    C --> D[Compute Gradients]
    D --> E[Update Weights]
    E --> A
    
    style A fill:#c8e6c9
    style C fill:#fff9c4
    style E fill:#bbdefb
```

**✅ Backpropagation from Scratch**
```python
import numpy as np

## Activation functions
def sigmoid(x):
    return 1 / (1 + np.exp(-x))

def sigmoid_derivative(x):
    return sigmoid(x) * (1 - sigmoid(x))

## 2-layer neural network
class SimpleNN:
    def __init__(self):
        # Initialize weights randomly
        self.W1 = np.random.randn(2, 3) * 0.1  # 2 inputs → 3 hidden
        self.b1 = np.zeros((1, 3))
        self.W2 = np.random.randn(3, 1) * 0.1  # 3 hidden → 1 output
        self.b2 = np.zeros((1, 1))
    
    def forward(self, X):
        # Layer 1
        self.z1 = X @ self.W1 + self.b1
        self.a1 = sigmoid(self.z1)
        
        # Layer 2
        self.z2 = self.a1 @ self.W2 + self.b2
        self.a2 = sigmoid(self.z2)
        
        return self.a2
    
    def backward(self, X, y, output):
        m = X.shape[0]  # Number of samples
        
        # Output layer gradients
        dz2 = output - y
        dW2 = (self.a1.T @ dz2) / m
        db2 = np.sum(dz2, axis=0, keepdims=True) / m
        
        # Hidden layer gradients (chain rule!)
        da1 = dz2 @ self.W2.T
        dz1 = da1 * sigmoid_derivative(self.z1)
        dW1 = (X.T @ dz1) / m
        db1 = np.sum(dz1, axis=0, keepdims=True) / m
        
        return dW1, db1, dW2, db2
    
    def update(self, dW1, db1, dW2, db2, learning_rate):
        self.W1 -= learning_rate * dW1
        self.b1 -= learning_rate * db1
        self.W2 -= learning_rate * dW2
        self.b2 -= learning_rate * db2
    
    def train(self, X, y, epochs, learning_rate):
        for epoch in range(epochs):
            # Forward pass
            output = self.forward(X)
            
            # Compute loss
            loss = np.mean((output - y)**2)
            
            # Backward pass
            dW1, db1, dW2, db2 = self.backward(X, y, output)
            
            # Update weights
            self.update(dW1, db1, dW2, db2, learning_rate)
            
            if epoch % 100 == 0:
                print(f"Epoch {epoch}: Loss = {loss:.6f}")

## XOR problem (classic test)
X = np.array([[0, 0],
              [0, 1],
              [1, 0],
              [1, 1]])
y = np.array([[0], [1], [1], [0]])  # XOR output

## Train
nn = SimpleNN()
nn.train(X, y, epochs=5000, learning_rate=0.5)

## Test
print("\nPredictions:")
predictions = nn.forward(X)
for i in range(len(X)):
    print(f"{X[i]} → {predictions[i][0]:.4f} (target: {y[i][0]})")
```

**💎 Interview Question: Backpropagation**

**Q: Explain backpropagation in simple terms**

**Perfect Answer:**
"Backpropagation is the algorithm for training neural networks. It has 2 phases:

**Forward Pass:**
- Input flows through network
- Each layer computes: output = activation(weights × input + bias)
- Final layer produces prediction
- Compute loss (error)

**Backward Pass:**
- Start from loss
- Use chain rule to compute gradient for each weight
- Propagate gradient backward through layers
- Each layer computes: local_gradient × gradient_from_next_layer

**Update:**
- Adjust each weight: weight -= learning_rate × gradient
- Repeat until loss is minimized

Key insight: Chain rule lets us efficiently compute gradients for all weights in one backward pass instead of computing them separately.

Real example: 3-layer network
- Forward: x → layer1 → layer2 → output → loss
- Backward: loss → ∂L/∂layer2 → ∂L/∂layer1 → ∂L/∂weights
- Each '→' is a chain rule multiplication!"

---


<a id="math-optimization-techniques"></a>
## 40 · OPTIMIZATION TECHNIQUES

**💙 Beyond Basic Gradient Descent**


<a id="math-variants-of-gradient-descent"></a>
### 40.1 · Variants of Gradient Descent

```mermaid
graph TD
    A[Gradient Descent Variants] --> B[Batch GD]
    A --> C[Stochastic GD]
    A --> D[Mini-batch GD]
    
    B --> E[Use all data<br/>Slow but stable]
    C --> F[Use 1 sample<br/>Fast but noisy]
    D --> G[Use small batch<br/>Best of both!]
    
    style D fill:#c8e6c9
    style G fill:#ffd700
```

**✅ Momentum**
```python
## Momentum: Accelerate in consistent direction
## Dampens oscillations

velocity = 0
momentum = 0.9
learning_rate = 0.01

for epoch in range(epochs):
    gradient = compute_gradient()
    
    # Update velocity
    velocity = momentum * velocity - learning_rate * gradient
    
    # Update weights
    weights += velocity

## Think of it as a ball rolling downhill
## Momentum helps it roll faster and not get stuck
```

**✅ Adam Optimizer (Most Popular!)**
```python
## Adam: Adaptive learning rates for each parameter
## Combines momentum + RMSprop

import numpy as np

class Adam:
    def __init__(self, learning_rate=0.001, beta1=0.9, beta2=0.999):
        self.lr = learning_rate
        self.beta1 = beta1
        self.beta2 = beta2
        self.m = None  # First moment
        self.v = None  # Second moment
        self.t = 0     # Time step
    
    def update(self, weights, gradients):
        if self.m is None:
            self.m = np.zeros_like(weights)
            self.v = np.zeros_like(weights)
        
        self.t += 1
        
        # Update moments
        self.m = self.beta1 * self.m + (1 - self.beta1) * gradients
        self.v = self.beta2 * self.v + (1 - self.beta2) * (gradients**2)
        
        # Bias correction
        m_hat = self.m / (1 - self.beta1**self.t)
        v_hat = self.v / (1 - self.beta2**self.t)
        
        # Update weights
        weights -= self.lr * m_hat / (np.sqrt(v_hat) + 1e-8)
        
        return weights

## Adam is default optimizer in most deep learning!
```

**💡 Choosing Optimizer**
```
Use Adam for:
✅ Default choice (works 90% of time)
✅ When you don't know what to use
✅ Complex neural networks

Use SGD with Momentum for:
✅ Very large models
✅ When you need best final performance
✅ When you have time to tune learning rate

Use RMSprop for:
✅ Recurrent neural networks
✅ Non-stationary objectives
```

---
