---
course: EE 502 Linear System Theory
type: homework
title: "HW1: MATLAB Basics, Instructions, Theory and Solutions"
tags: [ee502, homework, matlab]
assignment: hw1/EE502_MATLAB_HW1.pdf
script: hw1/ee502_hw1.m
report: hw1/report/EE502_HW1_Report.pdf
---
# EE 502 · Homework 1 · MATLAB Basics, Instructions and Solutions

> [!summary] In short
> - **How to Run & Folder Guide** explains every file created for HW1 and exact commands to re-run MATLAB R2026b and recompile the LaTeX PDF report on this machine.
> - **Part 1** covers the MATLAB basics needed for linear system theory: scripts, suppressing output with `;`, vectors, matrices, built-in linear algebra commands, and common pitfalls.
> - **Part 2** summarizes the EE 502 theory behind all 7 problems (from [[EE502 L03 - Vector spaces, norms and rank]], [[EE502 L04 - Equations, eigenvalues, diagonalization]], and [[EE502 L07 - Jordan form]]).
> - **Part 3** gives the full report-ready solution for every problem in the required order: **verbal answer first**, followed by the **commented MATLAB code** (with `;` suppressing intermediate output), the **actual MATLAB R2026b Command Window output**, and the **generated 3D figures**.

## How to Run & Folder Guide

### Folder layout
| File | Location | Purpose |
|---|---|---|
| Assignment PDF | `ee_502/hw1/EE502_MATLAB_HW1.pdf` | Original homework prompt (due Dec 6, 2026, 23:59) |
| Reference script | [ee502_hw1.m](file:///home/umaysamli/Desktop/university/ms/semester_2/ee_502/hw1/example_sol/ee502_hw1.m) | Complete runnable script solving Problems 1 to 7 (uses built-in `jordan(sym(A))`) |
| Your own script | [ee502_hw1.m](file:///home/umaysamli/Desktop/university/ms/semester_2/ee_502/hw1/real_sol/ee502_hw1.m) | Your self-written solution under `hw1/real_sol/` |
| Generated figures | `ee_502/hw1/example_sol/hw1_fig1_vectors_orthonormal.png`, `hw1_fig2_problem5_colspace.png` | 200 DPI 3D figures exported by `ee502_hw1.m` (also in `example_sol/report/` and `others/hw1/`) |
| LaTeX report source | [EE502_HW1_Report.tex](file:///home/umaysamli/Desktop/university/ms/semester_2/ee_502/hw1/example_sol/report/EE502_HW1_Report.tex) | Submission report with verbal answers, MATLAB code, verbatim outputs, and figures |
| Compiled PDF report | [EE502_HW1_Report.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/ee_502/hw1/example_sol/report/EE502_HW1_Report.pdf) | Ready-to-email 10-page report PDF |
| Obsidian study note | `EE_502_Linear_Systems_Theory/hw1/EE502 HW1 - MATLAB Basics and Solutions.md` | This instruction & study guide |

### Step 1: Run the MATLAB script
- **From a terminal (headless, via `~/.local/bin/matlab` wrapper):**
  ```bash
  matlab -batch "cd('/home/umaysamli/Desktop/university/ms/semester_2/ee_502/hw1/example_sol'); ee502_hw1"
  ```
- **From MATLAB GUI (interactive):**
  1. Launch MATLAB simply by typing `matlab` in any terminal (the `~/.local/bin/matlab` wrapper automatically sets `QT_QPA_PLATFORM=xcb` and opens the Desktop GUI detached).
  2. Open `ee502_hw1.m` in the Editor (`edit ee502_hw1.m`).
  3. Click **Run** (or press `F5`) to execute all sections, or **Run Section** (`Ctrl+Enter`) to step through one problem (`%% Problem k`) at a time and inspect every variable in the **Workspace** pane.

### Step 2: Recompile the LaTeX report (if you edit `.tex`)
```bash
cd /home/umaysamli/Desktop/university/ms/semester_2/ee_502/hw1/example_sol/report
latexmk -pdf -interaction=nonstopmode EE502_HW1_Report.tex
```

### Step 3: What to submit by email
Attach your report PDF (for reference: [EE502_HW1_Report.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/ee_502/hw1/example_sol/report/EE502_HW1_Report.pdf)) and send via email before **Sunday, December 6, 2026 at 23:59**.

---

## Part 1: MATLAB Basics for EE 502

### 1.1 Scripts, sections, and suppressing output
A MATLAB script is a plain `.m` file (for example `ee502_hw1.m`) executed top to bottom.

- Start every script with `clear; clc; close all;` to clear old variables, clear the Command Window, and close old figure windows.
- Use `%` for comments and `%% Title` to divide the script into runnable sections (also used by MATLAB **Publish** / **Live Editor** to export a clean report).
- **Put a semicolon `;` at the end of every assignment** whose value you do not need to show. Without `;`, MATLAB prints the entire variable to the Command Window.
- Use `fprintf(...)` for formatted text/numbers and `disp(M)` to display a final matrix cleanly.

### 1.2 Vectors and matrices

| Syntax | Meaning | Example |
|---|---|---|
| `[a, b, c]` or `[a b c]` | Row vector ($1 \times 3$) | `r = [1 2 3];` |
| `[a; b; c]` | Column vector ($3 \times 1$) | `x1 = [2; -3; 1];` |
| `[r1; r2; r3]` | Matrix (semicolon starts a new row) | `A = [4 1 -1; 3 2 0; 1 1 0];` |
| `[A, y]` | Horizontal concatenation (augmented matrix) | `Aug = [A5, y1];` |
| `A(i, j)` | Entry at row `i`, column `j` (1-indexed!) | `A(2, 3)` |
| `Q(:, 1)` | Entire column 1 of `Q` | `q1 = Q(:, 1);` |
| `size(A, 1)`, `size(A, 2)` | Number of rows $m$, number of columns $n$ | `n = size(A, 2);` |
| `A'` vs `A.'` | `'` is conjugate transpose ($A^*$); `.'` is plain transpose ($A^T$) | Identical for real matrices; different for complex matrices |
| `A * B` vs `A .* B` | Matrix multiplication vs element-wise multiplication | Always use `*` for linear algebra |

### 1.3 Built-in MATLAB functions used in HW1

| Task | MATLAB command | What it returns |
|---|---|---|
| Vector 1-norm, 2-norm, $\infty$-norm | `norm(x, 1)`, `norm(x, 2)`, `norm(x, inf)` | Scalar norm value (`norm(x)` defaults to 2-norm) |
| Orthonormal basis of column space | `Q = orth(X)` | Matrix whose columns are orthonormal and span $\mathcal{R}(X)$ (uses SVD) |
| Economy QR (Gram-Schmidt) | `[Q, R] = qr(X, 0)` | Orthonormal columns `Q` spanning $\mathcal{R}(X)$ (for full-column-rank `X`) |
| Matrix rank | `r = rank(A)` | Number of linearly independent columns (nonzero singular values) |
| Nullity | `size(A, 2) - rank(A)` | Dimension of the null space $\mathcal{N}(A)$ |
| Null space basis (orthonormal) | `N = null(A)` | Columns form an orthonormal basis of $\mathcal{N}(A)$ (via SVD) |
| Null space basis (rational) | `N = null(A, 'r')` | Exact-looking rational basis from `rref(A)` (easy to read by hand) |
| Reduced row echelon form | `rref([A, y])` | RREF of a matrix or augmented system |
| Solve $A\mathbf{x} = \mathbf{y}$ | `x = A \ y` | Exact solution if consistent & square/tall; basic solution if underdetermined; least-squares if inconsistent |
| Minimum-norm particular solution | `x = pinv(A) * y` | Moore-Penrose pseudoinverse solution (smallest $\lVert\mathbf{x}\rVert_2$ among all solutions) |
| Eigenvalues and eigenvectors | `[V, D] = eig(A)` | Numeric eigenvectors `V` and diagonal eigenvalues `D` (fails to give Jordan blocks for defective matrices) |
| Exact Jordan canonical form | `[V, J] = jordan(sym(A))` | Exact symbolic Jordan form `J` and similarity matrix `V` with $V^{-1} A V = J$ (**requires Symbolic Math Toolbox**) |

### 1.4 Four MATLAB traps to watch out for

> [!warning] Watch out
> 1. **`A \ y` does NOT warn you when no exact solution exists.** For an overdetermined inconsistent system (like Problem 5, case b), MATLAB quietly returns the least-squares vector $\hat{\mathbf{x}}$ that minimizes $\|A\mathbf{x} - \mathbf{y}\|_2$. Always test `rank(A) == rank([A, y])` (and check the residual `norm(A*x - y)`).
> 2. **`null(A)` vs `null(A, 'r')`.** `null(A)` gives unit-length decimal vectors from SVD; `null(A, 'r')` gives clean integer/rational vectors from RREF. Both span the exact same null space.
> 3. **Always pass `sym(A)` to `jordan(...)`.** `jordan` comes from the **Symbolic Math Toolbox** (installed via `mpm` into `~/MATLAB`). Passing `sym(A)` guarantees exact rational/algebraic arithmetic with zero floating-point rounding error.
> 4. **Auto-scaling in `quiver3`.** When plotting 3D vectors, pass `0` as the 7th argument (`quiver3(0,0,0, v(1),v(2),v(3), 0)`) so MATLAB draws true vector lengths instead of shrinking or stretching arrows.
> 5. **MATLAB on Hyprland / Wayland.** The wrapper at `~/.local/bin/matlab` automatically handles `QT_QPA_PLATFORM=xcb` (for GUI `matlab`) and `QT_QPA_PLATFORM=offscreen` (for `matlab -batch`). To install future toolboxes without Qt Add-On Installer crashes, use `~/.local/bin/mpm install --release=R2026b --destination=~/MATLAB --products=...`.

---

## Part 2: EE 502 Topics Covered in HW1

| HW1 Problem | EE 502 Topic | Course Note |
|---|---|---|
| Problem 1 | Vector norms ($1$-norm, $2$-norm, $\infty$-norm) | [[EE502 L03 - Vector spaces, norms and rank]] |
| Problem 2 | Orthogonality, orthonormal basis, Gram-Schmidt / SVD | [[EE502 L03 - Vector spaces, norms and rank]] |
| Problems 3 & 4 | Rank, nullity, Rank-Nullity Theorem, null space basis | [[EE502 L03 - Vector spaces, norms and rank]] |
| Problems 5 & 6 | Linear equations $A\mathbf{x}=\mathbf{y}$: existence, uniqueness, particular & general solutions | [[EE502 L04 - Equations, eigenvalues, diagonalization]] |
| Problem 7 | Eigenvalues, diagonalization, generalized eigenvectors, Jordan canonical form | [[EE502 L04 - Equations, eigenvalues, diagonalization]], [[EE502 L07 - Jordan form]] |

### Key definitions and theorems used

1. **Vector norms** for $\mathbf{x} = [x_1, \dots, x_n]^T \in \mathbb{R}^n$:
   $$\|\mathbf{x}\|_1 = \sum_{i=1}^n \lvert x_i \rvert, \qquad \|\mathbf{x}\|_2 = \sqrt{\sum_{i=1}^n \lvert x_i \rvert^2}, \qquad \|\mathbf{x}\|_\infty = \max_{1 \le i \le n} \lvert x_i \rvert$$
2. **Orthonormal set**: vectors $\{\mathbf{q}_1, \dots, \mathbf{q}_k\}$ are orthonormal if $\mathbf{q}_i^T \mathbf{q}_j = \delta_{ij}$ (equivalently $Q^T Q = I_k$). If two nonzero vectors are already orthogonal ($\mathbf{x}_1^T \mathbf{x}_2 = 0$), normalizing each by its 2-norm ($\mathbf{q}_i = \mathbf{x}_i / \|\mathbf{x}_i\|_2$) immediately gives an orthonormal basis for $\operatorname{span}\{\mathbf{x}_1, \mathbf{x}_2\}$.
3. **Rank and nullity**: for $A \in \mathbb{R}^{m \times n}$, $\operatorname{rank}(A) = \dim \mathcal{R}(A)$ is the number of pivots, and $\operatorname{nullity}(A) = \dim \mathcal{N}(A)$ where $\mathcal{N}(A) = \{\mathbf{x} \in \mathbb{R}^n : A\mathbf{x} = \mathbf{0}\}$. By the **Rank-Nullity Theorem**:
   $$\operatorname{rank}(A) + \operatorname{nullity}(A) = n \quad (\text{number of columns})$$
4. **Existence and uniqueness of $A\mathbf{x} = \mathbf{y}$** ($m$ equations, $n$ unknowns):
   - A solution **exists** if and only if $\mathbf{y} \in \mathcal{R}(A)$, i.e., $\operatorname{rank}(A) = \operatorname{rank}([A \mid \mathbf{y}])$.
   - When a solution exists, it is **unique** if and only if $\operatorname{rank}(A) = n$ ($\operatorname{nullity}(A) = 0$).
   - Otherwise, there are infinitely many solutions with $p = n - \operatorname{rank}(A) = \operatorname{nullity}(A)$ **free parameters**: $\mathbf{x} = \mathbf{x}_p + \sum_{k=1}^p c_k \mathbf{v}_k$, where $\mathbf{x}_p$ is any particular solution and $\{\mathbf{v}_1, \dots, \mathbf{v}_p\}$ is a basis of $\mathcal{N}(A)$.
5. **Jordan canonical form**: every square matrix $A \in \mathbb{C}^{n \times n}$ is similar to a block-diagonal Jordan matrix $J = V^{-1} A V$ ($A V = V J$):
   - If $A$ has $n$ linearly independent eigenvectors (for example, $n$ distinct eigenvalues, or every repeated eigenvalue has geometric multiplicity equal to its algebraic multiplicity), $J$ is **diagonal**.
   - If a repeated eigenvalue $\lambda$ has geometric multiplicity $g = \operatorname{nullity}(A - \lambda I)$ smaller than its algebraic multiplicity $a$, $J$ has $g$ Jordan blocks for $\lambda$ with ones on the superdiagonal (built from chains of generalized eigenvectors).

---

## Part 3: HW1 Solutions (Report Format)

> [!info] Report format reminder
> Per the assignment instructions, each part below states the **verbal answer first**, followed by the **relevant MATLAB code** (with `;` suppressing unnecessary output) and the **expected Command Window output**. Run [ee502_hw1.m](file:///home/umaysamli/Desktop/university/ms/semester_2/ee_502/hw1/ee502_hw1.m) in MATLAB to capture the actual Command Window text and the two generated PNG figures for your submitted report.

---

### Problem 1: Vector Norms

**Question.** Find the 1-norm, 2-norm, and $\infty$-norm of $\mathbf{x}_1 = [2, -3, 1]^T$ and $\mathbf{x}_2 = [1, 1, 1]^T$.

**Verbal Answer.**
Using MATLAB's `norm(x, p)` function:
- For $\mathbf{x}_1 = [2, -3, 1]^T$:
  - 1-norm: $\|\mathbf{x}_1\|_1 = \lvert 2 \rvert + \lvert -3 \rvert + \lvert 1 \rvert = \mathbf{6}$
  - 2-norm: $\|\mathbf{x}_1\|_2 = \sqrt{2^2 + (-3)^2 + 1^2} = \sqrt{14} \approx \mathbf{3.7417}$
  - $\infty$-norm: $\|\mathbf{x}_1\|_\infty = \max(\lvert 2 \rvert, \lvert -3 \rvert, \lvert 1 \rvert) = \mathbf{3}$
- For $\mathbf{x}_2 = [1, 1, 1]^T$:
  - 1-norm: $\|\mathbf{x}_2\|_1 = 1 + 1 + 1 = \mathbf{3}$
  - 2-norm: $\|\mathbf{x}_2\|_2 = \sqrt{1^2 + 1^2 + 1^2} = \sqrt{3} \approx \mathbf{1.7321}$
  - $\infty$-norm: $\|\mathbf{x}_2\|_\infty = \max(1, 1, 1) = \mathbf{1}$

Notice that for both vectors, the standard norm ordering $\|\mathbf{x}\|_\infty \le \|\mathbf{x}\|_2 \le \|\mathbf{x}\|_1$ holds.

**MATLAB Code.**
```matlab
%% Problem 1: 1-norm, 2-norm, and infinity-norm
x1 = [2; -3; 1];
x2 = [1; 1; 1];

x1_norm1   = norm(x1, 1);
x1_norm2   = norm(x1, 2);
x1_normInf = norm(x1, inf);

x2_norm1   = norm(x2, 1);
x2_norm2   = norm(x2, 2);
x2_normInf = norm(x2, inf);

fprintf('x1: 1-norm = %.4f, 2-norm = %.4f, inf-norm = %.4f\n', ...
    x1_norm1, x1_norm2, x1_normInf);
fprintf('x2: 1-norm = %.4f, 2-norm = %.4f, inf-norm = %.4f\n', ...
    x2_norm1, x2_norm2, x2_normInf);
```

**Command Window Output (MATLAB R2026b).**
```text
==================== PROBLEM 1 ====================
x1 = [2; -3; 1]:
  ||x1||_1   = 6.0000
  ||x1||_2   = 3.7417  (exact: sqrt(14))
  ||x1||_inf = 3.0000

x2 = [1; 1; 1]:
  ||x2||_1   = 3.0000
  ||x2||_2   = 1.7321  (exact: sqrt(3))
  ||x2||_inf = 1.0000
```

---

### Problem 2: Orthonormal Basis for $\operatorname{span}\{\mathbf{x}_1, \mathbf{x}_2\}$

**Question.** Find two orthonormal vectors that span the same space as $\mathbf{x}_1$ and $\mathbf{x}_2$ from Problem 1.

**Verbal Answer.**
First, the inner product is $\mathbf{x}_1^T \mathbf{x}_2 = (2)(1) + (-3)(1) + (1)(1) = 0$, so $\mathbf{x}_1$ and $\mathbf{x}_2$ are **already orthogonal**! Because $X^T X = \operatorname{diag}(14, 3)$ is already diagonal, MATLAB's `orth([x1, x2])` (SVD-based) and Gram-Schmidt normalization both produce the same two orthonormal vectors (up to a $\pm 1$ sign flip on each column):

$$\mathbf{q}_1 = \frac{\mathbf{x}_1}{\|\mathbf{x}_1\|_2} = \frac{1}{\sqrt{14}}\begin{bmatrix} 2 \\ -3 \\ 1 \end{bmatrix} \approx \begin{bmatrix} 0.5345 \\ -0.8018 \\ 0.2673 \end{bmatrix}, \qquad \mathbf{q}_2 = \frac{\mathbf{x}_2}{\|\mathbf{x}_2\|_2} = \frac{1}{\sqrt{3}}\begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix} \approx \begin{bmatrix} 0.5774 \\ 0.5774 \\ 0.5774 \end{bmatrix}$$

Verification confirms that $Q^T Q = I_2$ (both vectors have unit length and $\mathbf{q}_1^T \mathbf{q}_2 = 0$) and $\operatorname{rank}([X, Q]) = \operatorname{rank}(X) = 2$, proving that $\{\mathbf{q}_1, \mathbf{q}_2\}$ spans the exact same 2D subspace in $\mathbb{R}^3$. Running [ee502_hw1.m](file:///home/umaysamli/Desktop/university/ms/semester_2/ee_502/hw1/ee502_hw1.m) also saves `hw1_fig1_vectors_orthonormal.png`, which plots the plane $\operatorname{span}\{\mathbf{x}_1, \mathbf{x}_2\}$, the original vectors, and the unit-length perpendicular vectors $\mathbf{q}_1, \mathbf{q}_2$ lying in that plane.

**MATLAB Code.**
```matlab
%% Problem 2: Orthonormal basis spanning {x1, x2}
X = [x1, x2];
inner_prod = x1' * x2;          % Verify orthogonality (= 0)
Q = orth(X);                    % Orthonormal basis for column space of X

fprintf('x1'' * x2 = %.4f\n', inner_prod);
disp('Orthonormal basis Q ='); disp(Q);
disp('Check Q'' * Q =');       disp(Q' * Q);
fprintf('rank(X) = %d, rank([X, Q]) = %d\n', rank(X), rank([X, Q]));
```

**Command Window Output (MATLAB R2026b).**
```text
==================== PROBLEM 2 ====================
Inner product x1' * x2 = 0.0000
Orthonormal basis Q = orth([x1, x2]):
   -0.5345   -0.5774
    0.8018   -0.5774
   -0.2673   -0.5774

Verification Q' * Q (should be I_2):
    1.0000    0.0000
    0.0000    1.0000

rank(X) = 2, rank([X, Q]) = 2  -> Same subspace spanned.
```
*(Note: SVD in `orth(X)` picks $-\mathbf{q}_1$ and $-\mathbf{q}_2$; flipping the sign of any basis vector gives an equally valid orthonormal basis of the exact same subspace.)*

![[hw1_fig1_vectors_orthonormal.png]]

---

### Problem 3: Ranks and Nullities

**Question.** Find the ranks and nullities of $\mathbf{A}_1$, $\mathbf{A}_2$, and $\mathbf{A}_3$.

**Verbal Answer.**
By the Rank-Nullity Theorem, $\operatorname{nullity}(A) = n - \operatorname{rank}(A)$ where $n = \text{size}(A, 2)$ is the number of columns:

| Matrix | Size ($m \times n$) | Rank | Nullity | Explanation |
|---|---|---|---|---|
| $\mathbf{A}_1$ | $3 \times 3$ | **2** | **1** | Column 1 is all zeros; columns 2 and 3 are independent ($2 + 1 = 3$). |
| $\mathbf{A}_2$ | $3 \times 3$ | **3** | **0** | Full rank ($\det(\mathbf{A}_2) = -1 \neq 0$); all 3 columns are independent ($3 + 0 = 3$). |
| $\mathbf{A}_3$ | $3 \times 4$ | **3** | **1** | Already in row-echelon form with pivots in columns 1, 2, and 4; column 3 is free ($3 + 1 = 4$). |

**MATLAB Code.**
```matlab
%% Problem 3: Ranks and nullities
A1 = [0 1 0; 0 0 0; 0 0 1];
A2 = [4 1 -1; 3 2 0; 1 1 0];
A3 = [1 2 3 4; 0 -1 -2 2; 0 0 0 1];

r1 = rank(A1);  nullity1 = size(A1, 2) - r1;
r2 = rank(A2);  nullity2 = size(A2, 2) - r2;
r3 = rank(A3);  nullity3 = size(A3, 2) - r3;

fprintf('A1: rank = %d, nullity = %d\n', r1, nullity1);
fprintf('A2: rank = %d, nullity = %d\n', r2, nullity2);
fprintf('A3: rank = %d, nullity = %d\n', r3, nullity3);
```

**Command Window Output (MATLAB R2026b).**
```text
==================== PROBLEM 3 ====================
A1 (3x3): rank = 2, nullity = 1  (rank + nullity = 3)
A2 (3x3): rank = 3, nullity = 0  (rank + nullity = 3)
A3 (3x4): rank = 3, nullity = 1  (rank + nullity = 4)
```

---

### Problem 4: Bases of the Null Spaces

**Question.** Find bases of the null spaces of $\mathbf{A}_1$, $\mathbf{A}_2$, and $\mathbf{A}_3$ from Problem 3.

**Verbal Answer.**
Using `null(A, 'r')` (rational RREF basis) and `null(A)` (orthonormal SVD basis):
- **$\mathcal{N}(\mathbf{A}_1)$** (dimension 1): spanned by the single basis vector
  $$\mathbf{v}_1 = \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix}$$
  (This vector already has unit norm, so `null(A1)` and `null(A1, 'r')` agree up to sign.)
- **$\mathcal{N}(\mathbf{A}_2)$** (dimension 0): since $\mathbf{A}_2$ is invertible ($\operatorname{rank} = 3$, $\operatorname{nullity} = 0$), the null space is the **trivial zero subspace** $\{\mathbf{0}\}$. Its basis is the **empty set** $\emptyset$ (MATLAB returns an empty `3x0` matrix).
- **$\mathcal{N}(\mathbf{A}_3)$** (dimension 1): spanned by the single basis vector
  $$\mathbf{v}_3 = \begin{bmatrix} 1 \\ -2 \\ 1 \\ 0 \end{bmatrix} \quad \text{(rational)}, \qquad \text{or} \quad \hat{\mathbf{v}}_3 = \frac{1}{\sqrt{6}}\begin{bmatrix} 1 \\ -2 \\ 1 \\ 0 \end{bmatrix} \approx \begin{bmatrix} 0.4082 \\ -0.8165 \\ 0.4082 \\ 0 \end{bmatrix} \quad \text{(orthonormal)}$$

In both nontrivial cases, $\mathbf{A}_1 \mathbf{v}_1 = \mathbf{0}$ and $\mathbf{A}_3 \mathbf{v}_3 = \mathbf{0}$ hold to machine precision.

**MATLAB Code.**
```matlab
%% Problem 4: Bases of null spaces
N1_rat  = null(A1, 'r');   N1_orth = null(A1);
N2_rat  = null(A2, 'r');   N2_orth = null(A2);
N3_rat  = null(A3, 'r');   N3_orth = null(A3);

disp('Rational null basis of A1:');    disp(N1_rat);
disp('Orthonormal null basis of A1:'); disp(N1_orth);
disp('Null basis of A2 (empty = trivial {0}):'); disp(N2_rat);
disp('Rational null basis of A3:');    disp(N3_rat);
disp('Orthonormal null basis of A3:'); disp(N3_orth);
```

**Command Window Output (MATLAB R2026b).**
```text
==================== PROBLEM 4 ====================
--- Null space of A1 ---
Rational basis null(A1, 'r'):
     1
     0
     0

Orthonormal basis null(A1):
    -1
     0
     0

Check ||A1 * N1_rat||_2 = 0.00e+00

--- Null space of A2 ---
Null space is trivial: N(A2) = {0} (empty basis, 3x0 matrix).

--- Null space of A3 ---
Rational basis null(A3, 'r'):
     1
    -2
     1
     0

Orthonormal basis null(A3):
   -0.4082
    0.8165
   -0.4082
    0.0000

Check ||A3 * N3_rat||_2 = 0.00e+00
```

---

### Problem 5: Existence and Uniqueness for an Overdetermined System

**Question.** Consider
$$A_5 \mathbf{x} = \begin{bmatrix} 2 & -1 \\ -3 & 3 \\ -1 & 2 \end{bmatrix} \mathbf{x} = \begin{bmatrix} 1 \\ 0 \\ 1 \end{bmatrix} = \mathbf{y}_1$$
Does a solution exist? Is it unique? Does a solution exist if $\mathbf{y}_2 = [1, 1, 1]^T$?

**Verbal Answer.**
The coefficient matrix $A_5$ is $3 \times 2$ with $\operatorname{rank}(A_5) = 2$ (full column rank, equal to the number of unknowns $n = 2$).
1. **For $\mathbf{y}_1 = [1, 0, 1]^T$:** $\operatorname{rank}([A_5 \mid \mathbf{y}_1]) = 2 = \operatorname{rank}(A_5)$, so **a solution exists**. Because $\operatorname{rank}(A_5) = n = 2$ (no free variables, $\operatorname{nullity}(A_5) = 0$), the solution is **unique**:
   $$\mathbf{x} = \begin{bmatrix} 1 \\ 1 \end{bmatrix}$$
   Indeed, $A_5 [1, 1]^T = [2-1,\; -3+3,\; -1+2]^T = [1, 0, 1]^T$ with zero residual.
2. **For $\mathbf{y}_2 = [1, 1, 1]^T$:** $\operatorname{rank}([A_5 \mid \mathbf{y}_2]) = 3 \neq \operatorname{rank}(A_5) = 2$, so **no exact solution exists** ($\mathbf{y}_2$ does not lie in the 2D column space $\mathcal{R}(A_5)$).
   - *Important MATLAB note:* calling `A5 \ y2` still returns the least-squares vector $\hat{\mathbf{x}}_{\text{ls}} = [8/9, 10/9]^T \approx [0.8889, 1.1111]^T$, which has a nonzero residual $\|A_5 \hat{\mathbf{x}}_{\text{ls}} - \mathbf{y}_2\|_2 = 1/\sqrt{3} \approx 0.5774 \neq 0$. This is visualized in `hw1_fig2_problem5_colspace.png`.

**MATLAB Code.**
```matlab
%% Problem 5: Existence and uniqueness of A5*x = y
A5   = [2 -1; -3 3; -1 2];
y5_a = [1; 0; 1];
y5_b = [1; 1; 1];

rA5    = rank(A5);
rAug_a = rank([A5, y5_a]);
rAug_b = rank([A5, y5_b]);

fprintf('rank(A5) = %d, rank([A5, y1]) = %d, rank([A5, y2]) = %d\n', ...
    rA5, rAug_a, rAug_b);

x5_a = A5 \ y5_a;
fprintf('Unique solution for y1:\n'); disp(x5_a);
fprintf('Residual ||A5*x - y1||_2 = %.2e\n', norm(A5 * x5_a - y5_a));

x5_b_ls = A5 \ y5_b;
fprintf('No exact solution for y2. Least-squares residual = %.4f\n', ...
    norm(A5 * x5_b_ls - y5_b));
```

**Command Window Output (MATLAB R2026b).**
```text
==================== PROBLEM 5 ====================
Case (a): y = [1; 0; 1]
  rank(A5) = 2, rank([A5, y]) = 2, unknowns n = 2
  Solution EXISTS. Since rank(A5) == n (2 == 2), it is UNIQUE.
  Unique solution x =
    1.0000
    1.0000

  Residual ||A5*x - y||_2 = 3.14e-16

Case (b): y = [1; 1; 1]
  rank(A5) = 2, rank([A5, y]) = 3
  NO exact solution exists (rank(A5) ~= rank([A5, y])).
  Note: A5 \ y returns least-squares x_ls = [0.8889; 1.1111] with nonzero residual 0.5774.
```

![[hw1_fig2_problem5_colspace.png]]

---

### Problem 6: Particular Solution and Free Parameters

**Question.** Find a particular solution of
$$\begin{bmatrix} 1 & 2 & 3 & 4 \\ 0 & -1 & -2 & 2 \\ 0 & 0 & 0 & 1 \end{bmatrix} \mathbf{x} = \begin{bmatrix} 3 \\ 2 \\ 1 \end{bmatrix}$$
How many parameters do you have?

**Verbal Answer.**
Here $A_6$ is the same $3 \times 4$ matrix as $\mathbf{A}_3$ in Problem 3, with $\operatorname{rank}(A_6) = \operatorname{rank}([A_6 \mid \mathbf{y}_6]) = 3$, so the system is consistent.
- **Number of free parameters:** $n - \operatorname{rank}(A_6) = 4 - 3 = \mathbf{1}$ free parameter (corresponding to the 1-dimensional null space from Problem 4).
- **Particular solutions:** Since infinitely many solutions exist, MATLAB provides two standard particular solutions:
  1. **Basic particular solution** via `A6 \ y6`: MATLAB returns $\mathbf{x}_{p,\text{basic}} = [-1, 0, 0, 1]^T$ (with $x_3 = 0$).
  2. **Minimum-norm particular solution** via `pinv(A6) * y6`:
     $$\mathbf{x}_{p,\min} = \begin{bmatrix} -5/6 \\ -1/3 \\ 1/6 \\ 1 \end{bmatrix} \approx \begin{bmatrix} -0.8333 \\ -0.3333 \\ 0.1667 \\ 1.0000 \end{bmatrix}$$
- **Complete 1-parameter family of solutions:**
  $$\mathbf{x} = \begin{bmatrix} -1 \\ 0 \\ 0 \\ 1 \end{bmatrix} + c \begin{bmatrix} 1 \\ -2 \\ 1 \\ 0 \end{bmatrix}, \qquad c \in \mathbb{R}$$
  (Check: $c = 0$ gives $[-1, 0, 0, 1]^T$, $c = 1$ gives $[0, -2, 1, 1]^T$, and $c = 1/6$ gives $\mathbf{x}_{p,\min} = [-5/6, -1/3, 1/6, 1]^T$. All satisfy $A_6 \mathbf{x} = \mathbf{y}_6$ exactly.)

**MATLAB Code.**
```matlab
%% Problem 6: Particular solution and number of free parameters
A6 = [1 2 3 4; 0 -1 -2 2; 0 0 0 1];
y6 = [3; 2; 1];

n_params = size(A6, 2) - rank(A6);
xp_basic = A6 \ y6;
xp_min   = pinv(A6) * y6;
v_null   = null(A6, 'r');

fprintf('Number of free parameters = %d\n', n_params);
disp('Basic particular solution (A6 \ y6):');        disp(xp_basic);
disp('Minimum-norm particular solution (pinv):');    disp(xp_min);
disp('Null-space direction v:');                     disp(v_null);
fprintf('Residual (basic) = %.2e, Residual (pinv) = %.2e\n', ...
    norm(A6*xp_basic - y6), norm(A6*xp_min - y6));
```

**Command Window Output (MATLAB R2026b).**
```text
==================== PROBLEM 6 ====================
rank(A6) = 3, rank([A6, y6]) = 3 -> System is consistent.
Number of free parameters = n - rank(A6) = 4 - 3 = 1

Basic particular solution (A6 \ y6):
   -1.0000
         0
   -0.0000
    1.0000

Check ||A6*xp_basic - y6||_2 = 1.02e-15

Minimum-norm particular solution (pinv(A6) * y6):
   -0.8333
   -0.3333
    0.1667
    1.0000

Check ||A6*xp_min - y6||_2   = 3.14e-16

Null-space basis vector v (general solution is x = xp + c * v, c in R):
     1
    -2
     1
     0
```

---

### Problem 7: Jordan-Form Representations

**Question.** Find Jordan-form representations of $\mathbf{A}_1, \mathbf{A}_2, \mathbf{A}_3, \mathbf{A}_4$.

**Verbal Answer.**
Using MATLAB's built-in `[V, J] = jordan(sym(A))` from the Symbolic Math Toolbox computes the exact symbolic Jordan canonical form $J$ and invertible similarity matrix $V$ such that $J = V^{-1} A V$ (verified by `isequal(simplify(A_sym * V - V * J), sym(zeros(3))) == 1`):

1. **Matrix $\mathbf{A}_1$:** Upper triangular with three distinct real eigenvalues $\lambda \in \{3, 1, 2\}$. Therefore $\mathbf{A}_1$ is **diagonalizable**, and its Jordan form is purely diagonal (three $1 \times 1$ Jordan blocks):
   $$J_1 = \begin{bmatrix} 3 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 2 \end{bmatrix}, \qquad V_1 = \begin{bmatrix} 5 & 1 & 4 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{bmatrix}$$

2. **Matrix $\mathbf{A}_2$:** Companion matrix with characteristic polynomial $\det(\lambda I - \mathbf{A}_2) = \lambda^3 + 3\lambda^2 + 4\lambda + 2 = (\lambda + 1)(\lambda^2 + 2\lambda + 2)$. Its three eigenvalues are **distinct** ($\lambda_1 = -1$, $\lambda_2 = -1 - i$, $\lambda_3 = -1 + i$). Therefore $\mathbf{A}_2$ is **diagonalizable over $\mathbb{C}$**, with three $1 \times 1$ Jordan blocks:
   $$J_2 = \begin{bmatrix} -1 & 0 & 0 \\ 0 & -1 - i & 0 \\ 0 & 0 & -1 + i \end{bmatrix}$$

3. **Matrix $\mathbf{A}_3$:** Upper triangular with eigenvalues $\lambda = 2$ (algebraic multiplicity 1) and $\lambda = 1$ (algebraic multiplicity 2). Because $\operatorname{rank}(\mathbf{A}_3 - I) = 1$, the geometric multiplicity of $\lambda = 1$ is $\operatorname{nullity}(\mathbf{A}_3 - I) = 3 - 1 = 2$, matching its algebraic multiplicity. Hence $\mathbf{A}_3$ is **diagonalizable** (one $1 \times 1$ block for $\lambda = 2$, two $1 \times 1$ blocks for $\lambda = 1$):
   $$J_3 = \begin{bmatrix} 2 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad V_3 = \begin{bmatrix} -1 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{bmatrix}$$

4. **Matrix $\mathbf{A}_4$:** All three eigenvalues are $\lambda = 0$ (algebraic multiplicity 3). Checking powers: $\operatorname{rank}(\mathbf{A}_4) = 2 \implies \operatorname{nullity}(\mathbf{A}_4) = 1$ (only **one** independent eigenvector), $\operatorname{rank}(\mathbf{A}_4^2) = 1$, and $\mathbf{A}_4^3 = 0$ (nilpotent of index 3). Therefore $\mathbf{A}_4$ is **not diagonalizable** and has a single **$3 \times 3$ Jordan block** for $\lambda = 0$:
   $$J_4 = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & 0 \end{bmatrix}, \qquad V_4 = \begin{bmatrix} 5 & 4 & 0 \\ 0 & 20 & 1 \\ 0 & -25 & 0 \end{bmatrix}$$

**MATLAB Code.**
```matlab
%% Problem 7: Exact symbolic Jordan canonical forms
B1 = [1 4 10; 0 2 0; 0 0 3];
B2 = [0 1 0; 0 0 1; -2 -4 -3];
B3 = [1 0 -1; 0 1 0; 0 0 2];
B4 = [0 4 3; 0 20 16; 0 -25 -20];

matrices = {B1, B2, B3, B4};
names    = {'A1', 'A2', 'A3', 'A4'};

for k = 1:numel(matrices)
    A_sym  = sym(matrices{k});          % Exact symbolic matrix
    [V, J] = jordan(A_sym);             % Built-in Jordan form: V^(-1) * A * V = J
    ok     = isequal(simplify(A_sym * V - V * J), sym(zeros(3)));

    fprintf('--- Matrix %s ---\n', names{k});
    fprintf('Jordan canonical form J:\n'); disp(J);
    fprintf('Similarity transformation matrix V (so J = V^(-1) * %s * V):\n', names{k});
    disp(V);
    fprintf('Verification (%s * V == V * J): %d (1 = exact match)\n\n', names{k}, ok);
end
```

**Command Window Output (MATLAB R2026b + Symbolic Math Toolbox).**
```text
==================== PROBLEM 7 ====================
--- Matrix A1 ---
Jordan canonical form J:
[3, 0, 0]
[0, 1, 0]
[0, 0, 2]

Similarity transformation matrix V (so J = V^(-1) * A1 * V):
[5, 1, 4]
[0, 0, 1]
[1, 0, 0]

Verification (A1 * V == V * J): 1 (1 = exact match)

--- Matrix A2 ---
Jordan canonical form J:
[-1,        0,        0]
[ 0, - 1 - 1i,        0]
[ 0,        0, - 1 + 1i]

Similarity transformation matrix V (so J = V^(-1) * A2 * V):
[ 1,        -1i/2,         1i/2]
[-1, - 1/2 + 1i/2, - 1/2 - 1i/2]
[ 1,            1,            1]

Verification (A2 * V == V * J): 1 (1 = exact match)

--- Matrix A3 ---
Jordan canonical form J:
[2, 0, 0]
[0, 1, 0]
[0, 0, 1]

Similarity transformation matrix V (so J = V^(-1) * A3 * V):
[-1, 1, 0]
[ 0, 0, 1]
[ 1, 0, 0]

Verification (A3 * V == V * J): 1 (1 = exact match)

--- Matrix A4 ---
Jordan canonical form J:
[0, 1, 0]
[0, 0, 1]
[0, 0, 0]

Similarity transformation matrix V (so J = V^(-1) * A4 * V):
[5,   4, 0]
[0,  20, 1]
[0, -25, 0]

Verification (A4 * V == V * J): 1 (1 = exact match)
```

---

## Submission Checklist
- [x] Installed Symbolic Math Toolbox (`mpm`) and tested [ee502_hw1.m](file:///home/umaysamli/Desktop/university/ms/semester_2/ee_502/hw1/example_sol/ee502_hw1.m) in MATLAB R2026b using built-in `jordan(sym(A))` (exit code 0, all 7 problems verified).
- [x] Generated and inspected both figures (`hw1_fig1_vectors_orthonormal.png`, `hw1_fig2_problem5_colspace.png`).
- [x] Built the 10-page LaTeX report [EE502_HW1_Report.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/ee_502/hw1/example_sol/report/EE502_HW1_Report.pdf) with verbal answers first, commented MATLAB code (semicolons suppressing unnecessary output), verbatim MATLAB outputs, and captioned figures.
- [ ] Finish writing your own version in `hw1/real_sol/` and submit via e-mail before **Sunday, December 6, 2026 at 23:59**.

## Links
- Homework prompt (PDF): [EE502_MATLAB_HW1.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/ee_502/hw1/EE502_MATLAB_HW1.pdf)
- Reference MATLAB script: [ee502_hw1.m](file:///home/umaysamli/Desktop/university/ms/semester_2/ee_502/hw1/example_sol/ee502_hw1.m)
- Your script: [ee502_hw1.m](file:///home/umaysamli/Desktop/university/ms/semester_2/ee_502/hw1/real_sol/ee502_hw1.m)
- Reference LaTeX report (PDF): [EE502_HW1_Report.pdf](file:///home/umaysamli/Desktop/university/ms/semester_2/ee_502/hw1/example_sol/report/EE502_HW1_Report.pdf) (source: [EE502_HW1_Report.tex](file:///home/umaysamli/Desktop/university/ms/semester_2/ee_502/hw1/example_sol/report/EE502_HW1_Report.tex))
- Related lectures: [[EE502 L03 - Vector spaces, norms and rank]], [[EE502 L04 - Equations, eigenvalues, diagonalization]], [[EE502 L07 - Jordan form]]
