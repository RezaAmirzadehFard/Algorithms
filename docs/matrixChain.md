# Matrix Chain Multiplication
## Problem :
 >Given a chain `<A1, A2,...,An>` of `n` matrices, where `for i = 1, 2,...,n`, matrix `Ai` has dimension `pi-1 * pi`, fully parenthesize the product `A1A2...An` in way that **minimize** the number of scalar multiplications.

> The goal of the problem is that to find a way to parenthesize the sequence of matrices that yields the lowest cost. 
## Recursive Formula :

- `p[]` is an array that store dimension of the matrix chain
- `m[][]` is an array that saves minimum cost of the scalar multiplication of sequence `<Ai,Ai+1,...,Aj>`
- if `i == j`, then `m[i,j] = 0`

### Formula :

`m[i,j] = min(m[i,k] + m[k+1,j] + p[i-1] * p[k] * p[j])` & `i <= k < j`

## Suboptimality:
We prove **suboptimality** of a Dynamic Programming problem with **Proofing by Contradiction (برهان خلف)**.

### **Initial Assumption (فرض مسئله):**

Suppose we have a sequence of matrices: `A_1,A_2,...,A_n` where matrix `A_i` has dimensions `p_{i-1} * p_i`.

Our goal is to find the parenthesization of the matrix chain that minimizes the total number of scalar multiplications.

Suppose an optimal parenthesization of the matrix chain contains the following split at position `k`: `(A_1 ... A_k)(A_{k+1} ... A_n)`

**Visualization:**

```text
             Original Matrix Chain
(A₁    A₂    A₃    ...    Aₖ   ) (   Aₖ₊₁    ...    Aₙ)
|<--------------------------->|  |<---------------->|
       Left Subchain                Right Subchain
          A₁...Aₖ                       Aₖ₊₁...Aₙ
```

### **To Prove (Claim / حکم):**

An optimal parenthesization of the original matrix chain contains optimal parenthesizations of its subchains.

In other words, both subchains `A_1 ... A_k` and `A_{k+1} ... A_n` must be optimally parenthesized.

### **Assume the Opposite of Claim (فرض خلف):**

Assume that the original matrix chain has an optimal parenthesization, but at least one of its subchains is not optimally parenthesized.

Without loss of generality, suppose the left subchain `A_1 ... A_k` is not optimally parenthesized.

### **Find a Better Solution:**

Since the left subchain is not optimally parenthesized, there must exist another parenthesization that requires fewer scalar multiplications.

### **Replace the Subsolution:**

Replace the current parenthesization of the left subchain `A_1 ... A_k` with its optimal parenthesization, while keeping the right subchain and the final multiplication unchanged.

### **Obtain a Better Overall Solution:**

As a result, the total number of scalar multiplications required for the original matrix chain decreases.

This is because the optimal parenthesization of the left subchain requires fewer scalar multiplications, while the dimensions of the resulting matrix remain unchanged. Therefore, the cost of the final multiplication also remains unchanged.

### **Reach a Contradiction:**

However, this contradicts our initial assumption that the original matrix chain had an optimal parenthesization. **※**

### **Conclude Optimal Substructure:**

Therefore, our assumption must be false. Both subchains must have optimal parenthesizations.

### **Conclusion:**

Thus, we can conclude that the Matrix-Chain Multiplication Problem satisfies the **Optimal Substructure Property**: an optimal solution to the original problem contains optimal solutions to its subproblems.

## Top-Down :

```java
public class TopDown {
    public int topDownMatrixProduct(int[] p, int i, int j, int[][] m) {
        if (i >= j) {
            return 0;
        }
        if (m[i][j] > 0) {
            return m[i][j];
        }
        int min = Integer.MAX_VALUE;
        for (int k = i; k < j; k++) {
            int q = topDownMatrixProduct(p, i, k, m) + topDownMatrixProduct(p, k + 1, j, m) + (p[i - 1] * p[k] * p[j]);
            if (q < min) {
                min = q;
            }
        }
        m[i][j] = min;
        return min;
    }
}
```
> You need a find maximum method to above code works well. For complete code, details and other forms [click](dynamicProgarmming/rodcut/TopDownRodCut.java).

## Bottom-Up :

```java
public class BottomUp {
  public static int[][] matrixChainOrder(int[] p) {
    int n = p.length - 1;       // because p have indices of 0,1,...,n-1,n => length of p is n+1
    int[][] m = new int[n + 1][n + 1];
    int[][] s = new int[n + 1][n + 1];

    for (int i = 0; i < n; i++) { // the minimum cost for sequences with size of one
      m[i][i] = 0;
    }

    for (int l = 2; l <= n; l++) { // is the chain length
      for (int i = 1; i <= n - l + 1; i++) { // [1]*
        int j = l + i - 1;
        int min = Integer.MAX_VALUE;
        for (int k = i; k < j; k++) { // find best k for range between i, j (k: is the last position that multiply occurs between two matrices
          int q = m[i][k] + m[k + 1][j] + p[i - 1] * p[k] * p[j];
          if (q < min) {
            min = q;
            s[i][j] = k;
          }
        }
        m[i][j] = min;
      }
    }
    return m;
  }
}
```
> You need a find maximum method to above code works well. For complete code, details and other forms [click](dynamicProgarmming/rodcut/BottomUpRodCut.java).


## Time Complexity:
- O(n^3)
## Space Complexity:
We use 2 dimension array with size of (n*n) for memoization, so Space Complexity is O(n^2).

# Matrix-Chain Multiplication

**Given:**

Suppose we have a sequence of `n` matrices:

\[
A_1,A_2,A_3,\ldots,A_n
\]

The objective is to find the optimal parenthesization of the matrix chain so that the total number of scalar multiplications is minimized.

We define `p` as an array containing the dimensions of the matrices. Matrix `A_i` has dimensions:

\[
p[i-1]\times p[i]
\]

The recursive formula is:

\[
m[i,j]=
\begin{cases}
0 & i=j\\
\displaystyle\min_{i\leq k<j}
\{m[i,k]+m[k+1,j]+p[i-1]p[k]p[j]\}
& i<j
\end{cases}
\]

Where:
- `m[i][j]`: Minimum multiplication cost of multiplying matrices `A_i` through `A_j`.
- `k`: The position where we split the matrix chain.
- `p[i-1] * p[k] * p[j]`: Cost of multiplying the two resulting matrices.

---

## Top-Down:

```java
public class TopDown {
    public int topDownMatrixProduct(int[] p, int i, int j, int[][] m) {
        if (i >= j) {
            return 0;
        }

        if (m[i][j] > 0) {
            return m[i][j];
        }

        int min = Integer.MAX_VALUE;

        for (int k = i; k < j; k++) {
            int q = topDownMatrixProduct(p, i, k, m)
                  + topDownMatrixProduct(p, k + 1, j, m)
                  + (p[i - 1] * p[k] * p[j]);

            if (q < min) {
                min = q;
            }
        }

        m[i][j] = min;
        return min;
    }
}
```

> You need to initialize the memoization array `m` with zeros. You also need to call the method with `i = 1` and `j = n`, where `n = p.length - 1`.

For complete code and details, you can refer to the Matrix-Chain Multiplication implementation.

---

## Bottom-Up:

```java
public class BottomUp {
    public static int[][] matrixChainOrder(int[] p) {
        int n = p.length - 1;
        int[][] m = new int[n + 1][n + 1];
        int[][] s = new int[n + 1][n + 1];

        for (int i = 1; i <= n; i++) {
            m[i][i] = 0;
        }

        for (int l = 2; l <= n; l++) {
            for (int i = 1; i <= n - l + 1; i++) {
                int j = l + i - 1;
                int min = Integer.MAX_VALUE;

                for (int k = i; k < j; k++) {
                    int q = m[i][k] + m[k + 1][j]
                          + p[i - 1] * p[k] * p[j];

                    if (q < min) {
                        min = q;
                        s[i][j] = k;
                    }
                }

                m[i][j] = min;
            }
        }

        return m;
    }
}
```

> The array `m` stores the minimum multiplication costs, while `s` stores the optimal splitting positions. The `s` array is useful for reconstructing the optimal parenthesization.

---

# Time Complexity:

## **Brute Force**

Time complexity of the Matrix-Chain Multiplication problem without applying *Dynamic Programming* is exponential.

- Given a chain of `n` matrices.
- At each step, we can split the chain at any position `k`, where `i <= k < j`.
- Each split creates two smaller subproblems, which must also be solved recursively.

The number of possible parenthesizations of a chain of `n` matrices is given by the Catalan number:
`C_{n-1}=\frac{1}{n}\binom{2n-2}{n-1}`

The asymptotic growth of the Catalan number is:
`C_{n-1}=\Theta\left(\frac{4^n}{n^{3/2}}\right)`

Therefore, the brute-force approach has exponential time complexity:
`O(4^n)`

*Note:* This represents the number of possible parenthesizations. The actual recursive algorithm also performs multiplication-cost calculations at each internal node, but its overall complexity remains exponential.

## **Dynamic Programming**

We can apply Dynamic Programming to solve the Matrix-Chain Multiplication problem using two approaches.

### **Top-Down**

In the Top-Down approach, we use a recursive tree to calculate the time complexity of the Matrix-Chain Multiplication problem.

Consider a chain of `n` matrices:

- Initially, we have one subproblem of length `n`.
- We try all `n-1` possible splitting positions.
- For each split, we recursively solve the left and right subproblems.
- Using memoization, each distinct subproblem `m[i][j]` is calculated only once.

The important point is that there are two dimensions in our subproblems:
`1 <= i <= j <= n`

Therefore, the total number of distinct subproblems is:
`(n(n+1))/2`

However, calculating each subproblem requires trying all possible splitting positions.

For a subproblem of length `l`, the number of possible splitting positions is:
`l-1`

We can calculate the total number of operations by considering all possible chain lengths.

For example, the number of subproblems for each chain length is:

| Chain length | Number of subproblems | Splitting positions per subproblem |
|:---:|:---:|:---:|
| 1 | n | 0 |
| 2 | n-1 | 1 |
| 3 | n-2 | 2 |
| 4 | n-3 | 3 |
| ... | ... | ... |
| n | 1 | n-1 |

Therefore, the total number of operations is:
`T(n)=n(0)+(n-1)(1)+(n-2)(2)+...+1(n-1)`

Rearranging:
`T(n)=\sum_{l=2}^{n}(n-l+1)(l-1)`

We can simplify this summation:
`T(n)=\frac{n(n-1)(n+1)}{6}`

Therefore:
`T(n)=\frac{n^3-n}{6}`

The dominant term is `n^3`. Consequently, the time complexity of the Top-Down approach is:
`O(n^3)`

**Important:** Memoization prevents recalculating the same subproblems, but it does not eliminate the need to examine all possible splitting positions for each subproblem.

### **Bottom-Up**

In the Bottom-Up approach, we use asymptotic analysis to calculate the time complexity.

In the Bottom-Up code, we have three nested for-loops:

```java
for (int l = 2; l <= n; l++) {
    for (int i = 1; i <= n - l + 1; i++) {
        int j = l + i - 1;

        for (int k = i; k < j; k++) {
            // ...
        }
    }
}
```

Let's examine the number of iterations of each loop.

| Chain length `l` | Index `i` | Number of iterations of `k` |
|:---:|:---|:---:|
| 2 | 1, 2, 3, ..., n-1 | 1 |
| 3 | 1, 2, 3, ..., n-2 | 2 |
| 4 | 1, 2, 3, ..., n-3 | 3 |
| 5 | 1, 2, 3, ..., n-4 | 4 |
| ... | ... | ... |
| n | 1 | n-1 |

Therefore, to calculate the time complexity of the Bottom-Up approach, we should sum up the number of iterations of the innermost loop.

Sum of iterations:
`T(n)=(n-1)(1)+(n-2)(2)+...+1(n-1)`

Which can be represented as:
`T(n)=\sum_{l=2}^{n}(n-l+1)(l-1)`

After simplifying:
`T(n)=(n(n-1)(n+1))/6`

Therefore:
`T(n)=(n^3-n)/6`

The dominant term is `n^3`.

So we can say the time complexity of the Bottom-Up approach is:
`O(n^3)`


# Space Complexity:

Space complexity of the Matrix-Chain Multiplication problem is:
`O(n^2)`

Because we use two-dimensional auxiliary arrays to store the subproblem values.

Let's examine both approaches:

**Top-Down:**

- We use a two-dimensional memoization array `m` with dimensions `(n+1) × (n+1)`.
- The maximum recursion depth is `O(n)`.

Therefore:

`S(n)=O(n^2)+O(n)`

`S(n)=O(n^2)`

**Bottom-Up:**

- We use two two-dimensional arrays, `m` and `s`.
- Each array has dimensions `(n+1) × (n+1)`.

Therefore:

`S(n)=O(n^2)+O(n^2)`

`S(n)=O(n^2)`

---

## Final Comparison

| Approach | Time Complexity | Space Complexity |
|---|:---:|:---:|
| Brute Force | O(4^n) | O(n) recursion stack |
| Top-Down | O(n^3) | O(n^2) |
| Bottom-Up | O(n^3) | O(n^2) |

**Key result:** Both Top-Down and Bottom-Up Dynamic Programming approaches achieve `O(n^3)` time complexity and `O(n^2)` space complexity.

---
### Example:

#### Given Matrix Table
| Matrix    | A1      | A2      | A3     | A4     | A5      | A6      |
|-----------|---------|---------|--------|--------|---------|---------|
| dimension | 30 * 35 | 35 * 15 | 15 * 5 | 5 * 10 | 10 * 20 | 20 * 25 |
 
- We store Dimension of matrices in a `p[]` array.
- Denote dimension of matrix `Ai` with `p[i-1]` and `p[i]`. `p[i-1]` and `p[i]` store inorder row and column of matrix `Ai`.
- #### Matrix Dimension Array:
| pi     | 0  | 1  | 2  | 3 | 4  | 5   | 6  |
|--------|----|----|----|---|----|-----|----|
| values | 30 | 35 | 15 | 5 | 10 | 20  | 25 |

- If we have a chain of matrices <A1, A2, A3, A4, A5, A6>  with dimensions that are shown in the Matrix Table, we want to fully parenthesize the product A1A2...A6 in a way that minimizes the number of scalar multiplications, we can obtain the cost with recursive formula:

- chain <A1, A2, A3, A4, A5, A6> with length of 6:


- `m[1,6] = min(m[1,k] + m[k+1,6] + p[0] * p[k] * p[6])` & `1 <= k < 6`

    - [ ] `k = 1` ==> m[1,1] + m[2,6] + p[0] * p[1] * p[6] = 0     + 10500 + 30 * 35 * 25 = 36750 
    - [ ] `k = 2` ==> m[1,2] + m[3,6] + p[0] * p[2] * p[6] = 15750 + 5375  + 30 * 15 * 25 = 32375
    - [x] `k = 3` ==> m[1,3] + m[4,6] + p[0] * p[3] * p[6] = 7875  + 3500  + 30 * 5  * 25 = 15125
    - [ ] `k = 4` ==> m[1,4] + m[5,6] + p[0] * p[4] * p[6] = 9375  + 5000  + 30 * 10 * 25 = 21875
    - [ ] `k = 5` ==> m[1,5] + m[6,6] + p[0] * p[5] * p[6] = 11875 + 0     + 30 * 20 * 25 = 26875


- `m[2,6] = min(m[2,k] + m[k+1,6] + p[1] * p[k] * p[6])` & `2 <= k < 6`

  - [ ] `k = 2` ==> m[2,2] + m[3,6] + p[1] * p[2] * p[6] = 0    + 5375 + 35 * 15 * 25 = 18500
  - [x] `k = 3` ==> m[2,3] + m[4,6] + p[1] * p[3] * p[6] = 2625 + 3500 + 35 * 5  * 25 = 10500
  - [ ] `k = 4` ==> m[2,4] + m[5,6] + p[1] * p[4] * p[6] = 4375 + 5000 + 35 * 10 * 25 = 18125
  - [ ] `k = 5` ==> m[2,5] + m[6,6] + p[1] * p[5] * p[6] = 7125 + 0  + 35 * 20 * 25 = 24625


- `m[3,6] = min(m[3,k] + m[k+1,6] + p[2] * p[k] * p[6])` & `3 <= k < 6`

    - [x] `k = 3` ==> m[3,3] + m[4,6] + p[2] * p[3] * p[6] = 0    + 3500 + 15 * 5  * 25 = 5375
    - [ ] `k = 4` ==> m[3,4] + m[5,6] + p[2] * p[4] * p[6] = 750  + 5000 + 15 * 10 * 25 = 9500
    - [ ] `k = 5` ==> m[3,5] + m[6,6] + p[2] * p[5] * p[6] = 2500 + 0    + 15 * 20 * 25 = 10000


- `m[4,6] = min(m[4,k] + m[k+1,6] + p[3] * p[k] * p[6])` & `4 <= k < 6`

    - [ ] `k = 4` ==> m[4,4] + m[5,6] + p[3] * p[4] * p[6] = 0    + 5000 + 5 * 10 * 25 = 6250
    - [x] `k = 5` ==> m[4,5] + m[6,6] + p[3] * p[5] * p[6] = 1000 + 0    + 5 * 20 * 25 = 3500


- `m[5,6] = min(m[5,k] + m[k+1,6] + p[1] * p[k] * p[6])` & `5 <= k < 6`

    - [x] `k = 5` ==> m[5,5] + m[6,6] + p[4] * p[5] * p[6] = 0 + 0 + 10 * 20 * 25 = 5000


- `m[4,5] = min(m[4,k] + m[k+1,5] + p[3] * p[k] * p[5])` & `4 <= k < 5`

  - [x] `k = 4` ==> m[4,4] + m[5,5] + p[3] * p[4] * p[5] = 0 + 0 + 5 * 10 * 20 = 1000


- `m[3,4] = min(m[3,k] + m[k+1,4] + p[2] * p[k] * p[4])` & `3 <= k < 4`

  - [x] `k = 3` ==> m[3,3] + m[4,4] + p[2] * p[3] * p[4] = 0 + 0 + 15 * 5 * 10 = 750


- `m[3,5] = min(m[3,k] + m[k+1,5] + p[2] * p[k] * p[5])` & `3 <= k < 5`

    - [x] `k = 3` ==> m[3,3] + m[4,5] + p[2] * p[3] * p[5] = 0 + 1000 + 15 * 5 * 20 = 2500
    - [ ] `k = 4` ==> m[3,4] + m[5,5] + p[2] * p[4] * p[5] = 750 + 0 + 15 * 10 * 20 = 3750


- `m[2,3] = min(m[2,k] + m[k+1,3] + p[1] * p[k] * p[3])` & `2 <= k < 3`

    - [x] `k = 2` ==> m[2,2] + m[3,3] + p[1] * p[2] * p[3] = 0 + 0 + 35 * 15 * 5 = 2625


- `m[2,4] = min(m[2,k] + m[k+1,4] + p[1] * p[k] * p[4])` & `2 <= k < 4`

    - [ ] `k = 2` ==> m[2,2] + m[3,4] + p[1] * p[2] * p[4] = 0 + 750 + 35 * 15 * 10 = 6000
    - [x] `k = 3` ==> m[2,3] + m[4,4] + p[1] * p[3] * p[4] = 2625 + 0 + 35 * 5 * 10 = 4375


- `m[2,5] = min(m[2,k] + m[k+1,5] + p[1] * p[k] * p[5])` & `2 <= k < 5`

    - [ ] `k = 2` ==> m[2,2] + m[3,5] + p[1] * p[2] * p[5] = 0 + 2500 + 35 * 15 * 20 = 13000
    - [x] `k = 3` ==> m[2,3] + m[4,5] + p[1] * p[3] * p[5] = 2625 + 1000 + 35 * 5 * 20 = 7125
    - [ ] `k = 4` ==> m[2,4] + m[5,5] + p[1] * p[4] * p[5] = 4375 + 0 + 35 * 10 * 20 = 11375


- `m[1,2] = min(m[1,k] + m[k+1,2] + p[0] * p[k] * p[2])` & `1 <= k < 2`

    - [x] `k = 1` ==> m[1,1] + m[2,2] + p[0] * p[1] * p[2] = 0 + 0 + 30 * 35 * 15 = 15750 


- `m[1,3] = min(m[1,k] + m[k+1,3] + p[0] * p[k] * p[3])` & `1 <= k < 3`

    - [x] `k = 1` ==> m[1,1] + m[2,3] + p[0] * p[1] * p[3] = 0 + 2625 + 30 * 35 * 5 = 7875
    - [ ] `k = 2` ==> m[1,2] + m[3,3] + p[0] * p[2] * p[3] = 15750 + 0 + 30 * 15 * 5 = 18000


- `m[1,4] = min(m[1,k] + m[k+1,4] + p[0] * p[k] * p[4])` & `1 <= k < 4`

    - [ ] `k = 1` ==> m[1,1] + m[2,4] + p[0] * p[1] * p[4] = 0 + 4375 + 30 * 35 * 10 = 14875
    - [ ] `k = 2` ==> m[1,2] + m[3,4] + p[0] * p[2] * p[4] = 15750 + 750 + 30 * 15 * 10 = 21000
    - [x] `k = 3` ==> m[1,3] + m[4,4] + p[0] * p[3] * p[4] = 7875 + 0 + 30 * 5 * 10 = 9375


- `m[1,5] = min(m[1,k] + m[k+1,5] + p[0] * p[k] * p[5])` & `1 <= k < 5`

    - [ ] `k = 1` ==> m[1,1] + m[2,5] + p[0] * p[1] * p[5] = 0 + 7125 + 30 * 35 * 20 = 28125
    - [ ] `k = 2` ==> m[1,2] + m[3,5] + p[0] * p[2] * p[5] = 15750 + 2500 + 30 * 15 * 20 = 27250
    - [x] `k = 3` ==> m[1,3] + m[4,5] + p[0] * p[3] * p[5] = 7875 + 1000 + 30 * 5 * 20 = 11875
    - [ ] `k = 4` ==> m[1,4] + m[5,5] + p[0] * p[4] * p[5] = 9375 + 0 + 30 * 10 * 20 = 15375


> Result of fully parenthesize:  `((A1) * ( (A2) * (A3) ) ) * (( (A4) * (A5)) * A6)`
---


# Recursion Trees

## 1. Parenthesization Recursion Tree

This tree illustrates how the original matrix chain is divided into smaller subchains according to the optimal split position `k`.

The optimal divisions are: `m[1,6]`: k = 3, `m[1,3]`: k = 1, `m[2,3]`: k = 2, `m[4,6]`: k = 5, `m[4,5]`: k = 4

```mermaid
flowchart TD
    A["A1 A2 A3 A4 A5 A6"]

    A -->|k = 3| B["A1 A2 A3"]
    A -->|k = 3| C["A4 A5 A6"]

    B -->|k = 1| D["A1"]
    B -->|k = 1| E["A2 A3"]

    E -->|k = 2| F["A2"]
    E -->|k = 2| G["A3"]

    C -->|k = 5| H["A4 A5"]
    C -->|k = 5| I["A6"]

    H -->|k = 4| J["A4"]
    H -->|k = 4| K["A5"]

    classDef leaf stroke:#38761d,color:#
    class D,F,G,I,J,K leaf
```

### Final Parenthesization

```text
(A1 × (A2 × A3)) × ((A4 × A5) × A6)
```

---

## 2. Recursive Formula Tree

This tree illustrates how the dynamic programming recurrence is applied at each selected subproblem.

For each node, we show:

- The subproblem `m[i,j]`.
- The selected split position `k`.
- The recursive subproblems.
- The minimum cost.

```mermaid
flowchart TD
    A["m[1,6] = 15125<br/>k = 3<br/>min(36750, 32375, 15125, 21875, 26875)"]

    A -->|"m[1,3] = 7875"| B["m[1,3]<br/>k = 1<br/>min(7875, 18000)"]
    A -->|"m[4,6] = 3500"| C["m[4,6]<br/>k = 5<br/>min(6250, 3500)"]

    B -->|"m[1,1] = 0"| D["m[1,1] = 0"]
    B -->|"m[2,3] = 2625"| E["m[2,3]<br/>k = 2<br/>2625"]

    E --> F["m[2,2] = 0"]
    E --> G["m[3,3] = 0"]

    C -->|"m[4,5] = 1000"| H["m[4,5]<br/>k = 4<br/>1000"]
    C -->|"m[6,6] = 0"| I["m[6,6] = 0"]

    H --> J["m[4,4] = 0"]
    H --> K["m[5,5] = 0"]

    classDef result stroke:#38761d,color:#11
    classDef leaf stroke:#666,color:#1
    class D,F,G,I,J,K leaf
    class A,B,C,E,H result
```

### Understanding the Calculation at Each Node

For example, the root node represents:

`m[1,6] = min{1 <= k < 6}`

Its five possible calculations are:

| Split k | Calculation | Cost |
|---|---|---:|
| 1 | 0 + 10500 + 30 × 35 × 25 | 36750 |
| 2 | 15750 + 5375 + 30 × 15 × 25 | 32375 |
| 3 | 7875 + 3500 + 30 × 5 × 25 | **15125** |
| 4 | 9375 + 5000 + 30 × 10 × 25 | 21875 |
| 5 | 11875 + 0 + 30 × 20 × 25 | 26875 |

Therefore:

`m[1,6] = 15125`

The same procedure is applied to the two selected subproblems:

`m[1,3] = 7875`

`m[4,6] = 3500`

The recursion stops when `i = j`, because a single matrix requires no scalar multiplication:
`m[i,i] = 0`

---

## 3. Final Result

**Minimum number of scalar multiplications:**
`15125`

**Optimal parenthesization:**
`(A_1(A_2A_3))((A_4A_5)A_6)`

### Optimal Multiplication Order

1. Multiply `A2 × A3`.
2. Multiply `A1 × (A2 × A3)`.
3. Multiply `A4 × A5`.
4. Multiply `(A4 × A5) × A6`.
5. Multiply the two resulting matrices.

**Note:** The second tree shows the optimal recursive path, not every recursive call considered by the naive algorithm. The `min()` expressions show the alternative split costs evaluated at each selected subproblem.


## Bottom-Up Tabulation

- Table of minimum number of scalar multiplications:
  - The minimum number of scalar multiplications to multiply the 6 matrices is `m[1,6] = 15125`

| `i\j` | j       | 1  | 2     | 3    |  4   | 5     | 6     |
|:-----:|---------|----|-------|------|:----:|-------|-------|
|   i   | `Ai\Aj` | A1 | A2    | A3   |  A4  | A5    | A6    |
|   1   | A1      | 0  | 15750 | 7875 | 9375 | 11875 | 15125 |
|   2   | A2      | -  | 0     | 2625 | 4375 | 7125  | 10500 |
|   3   | A3      | -  | -     | 0    | 750  | 2500  | 5375  |
|   4   | A4      | -  | -     | -    |  0   | 1000  | 3500  |
|   5   | A5      | -  | -     | -    |  -   | 0     | 5000  |
|   6   | A6      | -  | -     | -    |  -   | -     | 0     |

- Table of last multiply position between two subproblems:

| `i\j` | j       | 1  | 2  | 3  | 4  | 5  | 6  |
|:-----:|---------|----|----|----|:--:|----|----|
|   i   | `Ai\Aj` | A1 | A2 | A3 | A4 | A5 | A6 |
|   1   | A1      | 0  | 1  | 1  | 3  | 3  | 3  |
|   2   | A2      | -  | 0  | 2  | 3  | 3  | 3  |
|   3   | A3      | -  | -  | 0  | 3  | 3  | 3  |
|   4   | A4      | -  | -  | -  | 0  | 4  | 5  |
|   5   | A5      | -  | -  | -  | -  | 0  | 5  |
|   6   | A6      | -  | -  | -  | -  | -  | 0  |

