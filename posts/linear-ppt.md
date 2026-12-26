# 线性代数 PPT 定理与例题整理

> 来源：
> 1. 《线性代数（4.1 n 维向量及其运算）》第十讲（宫丰奎，通信工程学院 ISN 国重 Hercules课题组），共 49 页
> 2. 《第三章 第 2 节》（3.2 矩阵秩的性质 + 3.3 线性方程组的解），共 28 页
>
> 说明：两份 PPT 的公式均为 MathType OLE 对象，本文档由公式对象（MTEF 流 / WMF / EMF 渲染）逐页恢复。
> 个别动画分步展示的题面无法百分之百复原，已用「※」标注。

---

# 一、4-1 n 维向量及其运算（第十讲）——回顾复习

## 1. 定义与知识要点

**定义 3.1**：$n$ 个有次序的数 $a_1, a_2, \cdots, a_n$ 组成的数组称为 **n 维向量**，$a_i$ 称为向量的第 $i$ 个分量。
- 分量全为实数的向量称为 **实向量**；
- 分量全为复数的向量称为 **复向量**。

**要点**：
- 向量是特殊的矩阵（只有一行或只有一列）；矩阵的所有运算准则（加減、数乘、转置、乘积、可逆、行列式）同样适用于向量。
- $Ax=b$ 中：$b$ 为常数列向量，$x$ 为未知数列向量。
- 矩阵按行、按列分块：$A=(\hat a_1,\hat a_2,\hat a_3,\hat a_4)$（按列分块）等表示法。

## 2. 例题

### 例1（计算乘积）
计算下列乘积：

**(1)** 列向量 × 行向量：

$$\begin{pmatrix}2\\-2\\3\end{pmatrix}(1\ \ 2)=\begin{pmatrix}2&4\\-2&-4\\3&6\end{pmatrix}$$

结论：列 × 行得到**矩阵**。

**(2)** 行 × 列型乘积，结果为 $B=(18\ \ 6)$（即 $B^T=(18,6)^T$ 为列向量形式）。

※ 第 (2) 小题题面为动画分步展示（系数 $2\times,\ -2\times,\ 3\times$ 逐步组合），完整题面无法从文件中恢复，以课件原动画为准。

### 例2（分块矩阵乘法，选择题）
设 $n$ 阶矩阵 $A$ 与 $B$ 的分块矩阵为 $A=(\alpha_1,\alpha_2,\cdots,\alpha_n)$（按列分块），$B=\begin{pmatrix}\beta_1\\ \beta_2\\ \vdots\\ \beta_n\end{pmatrix}$（按行分块），则关于分块矩阵乘积**不能成立**的等式是（　C　）。

- (A) $\ (\alpha_1,\alpha_2,\cdots,\alpha_n)\begin{pmatrix}\beta_1\\ \beta_2\\ \vdots\\ \beta_n\end{pmatrix}=\sum\limits_{k=1}^{n}\alpha_k\beta_k$ （成立）
- (B) $\ B(\alpha_1,\alpha_2,\cdots,\alpha_n)=(B\alpha_1,B\alpha_2,\cdots,B\alpha_n)$ （成立）
- (C) $\ (\alpha_1,\alpha_2,\cdots,\alpha_n)B=(\alpha_1 B,\alpha_2 B,\cdots,\alpha_n B)$ **（不成立）**：$\alpha_i$ 为 $n\times 1$ 列向量，$\alpha_iB$ 维度不符
- (D) $\ \begin{pmatrix}\beta_1\\ \beta_2\\ \vdots\\ \beta_n\end{pmatrix}(\alpha_1,\alpha_2,\cdots,\alpha_n)=\begin{pmatrix}\beta_1\alpha_1&\cdots&\beta_1\alpha_n\\ \vdots&\ddots&\vdots\\ \beta_n\alpha_1&\cdots&\beta_n\alpha_n\end{pmatrix}$ （成立）

### 例3（矩阵多项式求值）
设 $\alpha=\begin{pmatrix}1\\2\\3\end{pmatrix}$，$\beta=\begin{pmatrix}2\\-2\\1\end{pmatrix}$，$A=(\alpha\alpha^T)^2$，若 $f(x)=x^TAx$，则 $f(\beta)=$ ＿＿＿。

**解**：$A=(\alpha\alpha^T)^2=\alpha(\alpha^T\alpha)\alpha^T=14\,\alpha\alpha^T$，故

$$f(\beta)=\beta^TA\beta=14\,(\alpha^T\beta)^2=14\times(2-4+3)^2=\boxed{14}$$

（其中 $\alpha^T\beta=1$，$\alpha^T\alpha=14$。）

### 例4（秩 1 结构）
设 $A$ 的元素形如 $a_i b_j$（即 $A=(a_1,a_2,a_3)^T(b_1,b_2,b_3)=\alpha\beta^T$ 的列 × 行结构），求 $R(A)$。

**解**：$A$ 可分解为一个列向量与一个行向量的乘积 $A=\alpha\beta^T$，故当 $A\neq O$ 时 $R(A)=1$。

※ 本题为动画分步展示（逐列写出 $a_i\beta$ 结构），题面细节以原课件为准。

### 例5（对称性与正交投影矩阵）
设列向量 $x=(x_1,x_2,\cdots,x_n)^T$ 满足 $x^Tx=1$，$E$ 为 $n$ 阶单位阵，$H=E-2xx^T$。试证明 $H$ 是对称阵，且 $HH^T=E$。

**证明**：
- $H^T=(E-2xx^T)^T=E-2(xx^T)^T=E-2xx^T=H$，即 $H$ 是对称阵。
- $HH^T=(E-2xx^T)^2=E^2-4xx^T+4xx^Txx^T=E-4xx^T+4x(x^Tx)x^T=E-4xx^T+4xx^T=E$。∎

### 例6（行列式按列拆分，2 阶）
已知 $B=(\alpha_1,\alpha_2)$ 且 $|B|=|\alpha_1,\alpha_2|=-2$，$A=(2\alpha_1+\alpha_2,\ \alpha_1-\alpha_2)$，求 $|A|$。

**解**：
$$|A|=|2\alpha_1+\alpha_2,\ \alpha_1-\alpha_2|=|2\alpha_1,\ \alpha_1-\alpha_2|+|\alpha_2,\ \alpha_1-\alpha_2|$$
$$=2|\alpha_1,\ -\alpha_2|+|\alpha_2,\ \alpha_1|=-2|\alpha_1,\alpha_2|-|\alpha_1,\alpha_2|=-3|\alpha_1,\alpha_2|=-3\times(-2)=\boxed{6}$$

### 例7（行列式按列拆分，3 阶）
设 $|A|=|\alpha_1,\alpha_2,\alpha_3|=1$，$B=(\alpha_1+\alpha_2+\alpha_3,\ \alpha_1+2\alpha_2+4\alpha_3,\ \alpha_1+3\alpha_2+9\alpha_3)$，求 $|B|$。

**解**（课件用列变换逐步化简）：
$$|B|=\big|\alpha_1+\alpha_2+\alpha_3,\ \alpha_1+2\alpha_2+4\alpha_3,\ \alpha_1+3\alpha_2+9\alpha_3\big|$$
$$\xrightarrow{c_2-c_1,\ c_3-c_2}=\big|\alpha_1+\alpha_2+\alpha_3,\ \alpha_2+3\alpha_3,\ \alpha_2+5\alpha_3\big|$$
$$\xrightarrow{c_3-c_2}=\big|\alpha_1+\alpha_2+\alpha_3,\ \alpha_2+3\alpha_3,\ 2\alpha_3\big|\ \longrightarrow\ \big|\alpha_1,\ \alpha_2,\ 2\alpha_3\big|=2|\alpha_1,\alpha_2,\alpha_3|=2|A|=2$$

**另一看法**：$B=A\cdot V$，其中 $V=\begin{pmatrix}1&1&1\\1&2&3\\1&4&9\end{pmatrix}$ 为范德蒙德型矩阵，$|V|=(2-1)(3-1)(3-2)=2$，故 $|B|=|A||V|=2$。

### 例8（行列式拆分，4 阶，经典题）
设 4 阶矩阵 $A=(\alpha,\gamma_2,\gamma_3,\gamma_4)$，$B=(\beta,\gamma_2,\gamma_3,\gamma_4)$，其中 $\alpha,\beta,\gamma_2,\gamma_3,\gamma_4$ 均为 4 维列向量，且 $|A|=2$，$|B|=3$，求 $|A+B|$。

**解**：$A+B=(\alpha+\beta,\ 2\gamma_2,\ 2\gamma_3,\ 2\gamma_4)$，

$$|A+B|=2^3\big(|\alpha,\gamma_2,\gamma_3,\gamma_4|+|\beta,\gamma_2,\gamma_3,\gamma_4|\big)=8(|A|+|B|)=8\times5=\boxed{40}$$

### 例9（考研试题：秩）
设 $\alpha$ 为 $n$ 维列向量，$\alpha^T\alpha=1$，矩阵 $A=E-\alpha\alpha^T$，其中 $E$ 为 $n$ 阶单位阵。证明 $R(A)<n$。

**证法一**：因为 $\alpha^T\alpha=1$，所以 $\alpha$ 为 $n$ 维非零列向量。
$A\alpha=E\alpha-\alpha\alpha^T\alpha=\alpha-\alpha(\alpha^T\alpha)=\alpha-\alpha=0$，即 $A\alpha=0$。
齐次线性方程组 $Ax=0$ 有非零解，因此 $|A|=0$，即 $R(A)<n$。

**证法二**：$A^2=(E-\alpha\alpha^T)^2=E-2\alpha\alpha^T+\alpha(\alpha^T\alpha)\alpha^T=E-\alpha\alpha^T=A$，
即 $A^2-A=0$，$A(A-E)=0$，由秩的性质 9 得 $R(A)+R(A-E)\le n$；
又 $A-E=-\alpha\alpha^T$，$\alpha$ 为非零列向量，$R(\alpha\alpha^T)=R(A-E)=1$，故 $R(A)<n$。∎

### 例10（选择题：分块矩阵的秩与方程组）
设 $A$ 是 $n$ 阶矩阵，$\alpha$ 是 $n$ 维列向量，若 $R\begin{pmatrix}A&\alpha\\ \alpha^T&0\end{pmatrix}=R(A)$，则线性方程组（　　）。
- (A) $Ax=\alpha$ 必有无穷多个解
- (B) $Ax=\alpha$ 必有唯一解
- (C) $\begin{pmatrix}A&\alpha\\ \alpha^T&0\end{pmatrix}\begin{pmatrix}x\\y\end{pmatrix}=0$ 仅有零解
- (D) $\begin{pmatrix}A&\alpha\\ \alpha^T&0\end{pmatrix}\begin{pmatrix}x\\y\end{pmatrix}=0$ 必有非零解

**简析**：记 $M=\begin{pmatrix}A&\alpha\\ \alpha^T&0\end{pmatrix}$ 为 $n+1$ 阶矩阵，$R(M)=R(A)\le n<n+1$（未知数个数），故 $Mz=0$ 必有非零解，选 **(D)**；同时 $R(A,\alpha)\le R(M)=R(A)$ 得 $Ax=\alpha$ 有解，但解的个数不确定，(A)(B) 不对。

### 例11（等价标准形的应用，15 分题）
设 $A$ 为 $n$ 阶矩阵，证明：
1. $A$ 可表示为一个**可逆矩阵 $B$** 与一个**对称矩阵 $C$** 的乘积；
2. 若 $A$ 的秩为 1，则 $A$ 可表示为一个**列向量**与一个**行向量**的乘积。
（提示：用矩阵的等价标准形）

**证明**：
(1) 设 $A$ 的秩为 $r$，则 $A$ 的等价标准形为 $\begin{pmatrix}E_r&O\\O&O\end{pmatrix}$，即存在可逆阵 $P,Q$ 使
$$A=P\begin{pmatrix}E_r&O\\O&O\end{pmatrix}Q$$
令 $B=P(Q^T)^{-1}$（可逆），$C=Q^T\begin{pmatrix}E_r&O\\O&O\end{pmatrix}Q$（对称），则
$$A=P(Q^T)^{-1}\cdot Q^T\begin{pmatrix}E_r&O\\O&O\end{pmatrix}Q=BC$$

(2) 因 $A$ 的秩为 1，所以 $A$ 的等价标准形为 $\begin{pmatrix}1&O\\O&O\end{pmatrix}$，即
$$A=P\begin{pmatrix}1&O\\O&O\end{pmatrix}Q=P\begin{pmatrix}1\\O\end{pmatrix}\big(1\ \ O\big)Q$$
令列向量 $\alpha=P\begin{pmatrix}1\\O\end{pmatrix}$、行向量 $\beta^T=(1\ \ O)Q$，则 $A=\alpha\beta^T$。∎

### 例12（选择题：行满秩必有解）
非齐次线性方程组 $Ax=b$，其中 $A$ 是 $m\times n$ 矩阵，且 $R(A)=r$。则（　B　）
- (A) 当 $m=n$ 时方程组有解
- (B) 当 $m=r$ 时方程组有解 ✓
- (C) 当 $m<n$ 时方程组有解
- (D) 当 $m>n$ 时方程组无解

**证明要点（行满秩 ⇒ 有解）**：$R(A)=r=m$ 时，
$$m=R(A)\le R(A,b)\le \min\{m,\,n+1\}\le m \Rightarrow R(A,b)=m=R(A)$$
故方程组必有解。

### 例13（选择题：解的关系）
设 $A$ 为 $m\times n$ 矩阵，$b$ 是非零 $m$ 维列向量，分析以下 4 个命题并确定（　B　）：
1. 若 $Ax=b$ 有唯一解，则 $Ax=0$ 只有零解 ✓
2. 若 $Ax=b$ 有无穷组解，则 $Ax=0$ 有非零解 ✓
3. 若 $Ax=0$ 只有零解，则 $Ax=b$ 有唯一解 ✗（$Ax=b$ 可能无解）
4. 若 $Ax=0$ 有非零解，则 $Ax=b$ 有无穷多组解 ✗（$Ax=b$ 可能无解）

- (A) 只有①正确　(B) 只有①和②正确 ✓　(C) 只有①、②和③正确　(D) 4 个命题都正确

> 另外，第 28–31、36–39、42–44 页为**作业讲解**（题目为扫描截图，含两处被批注"不严密！""严重的概念错误"的作业），此处不逐题转录。
> "学在西电测试 10.1–10.7" 为随堂测验（截图形式）。

---

# 二、第三章 第 2 节

## 3.2 矩阵秩的性质（定理汇总）

设 $A$ 为 $m\times n$ 矩阵，$B$ 为 $n\times s$ 矩阵：

1. $0\le R(A_{m\times n})\le \min\{m,n\}$
2. $R(A^T)=R(A)$
3. 设 $k\neq 0$，则 $R(kA)=R(A)$
4. 若 $P$、$Q$ 可逆，则 $R(A)=R(PA)=R(AQ)=R(PAQ)$
5. $\max\{R(A),R(B)\}\le R(A,B)\le R(A)+R(B)$；特别地，当 $B=b$ 为非零列向量时，$R(A)\le R(A,b)\le R(A)+1$
6. $R(A_{m\times n}+B_{m\times n})\le R(A)+R(B)$
7. $R(AB)\le \min\{R(A),R(B)\}$
8. $R(AB)\ge R(A)+R(B)-n$
9. 若 $AB=O$，则 $R(A)+R(B)\le n$

### 性质 5 的证明
- 左边：$A$、$B$ 的最高阶非零子式总是 $(A,B)$ 的非零子式，故 $\max\{R(A),R(B)\}\le R(A,B)$。
- 右边：设 $R(A)=r$，$R(B)=s$，$U_1,U_2$ 分别是 $A^T,B^T$ 的行最简形，则 $(A,B)$ 经初等列变换化为 $\begin{pmatrix}U\\U\end{pmatrix}$ 型，$R(A,B)=R\begin{pmatrix}U\\U\end{pmatrix}\le r+s=R(A)+R(B)$。

### 性质 6 的证明
将 $A,B$ 按列分块 $A=(a_1,\cdots,a_n)$，$B=(b_1,\cdots,b_n)$，则
$(A+B,\ B)$ 可经初等列变换化为 $(A,\ B)$，故
$$R(A+B)\le R(A+B,\ B)=R(A,\ B)\le R(A)+R(B)$$

### 性质 7 的证明
由分块乘法 $(A,\ O)\begin{pmatrix}E&B\\ O&E\end{pmatrix}=(A,\ AB)$ 得 $R(AB)\le R(A,\ AB)=R(A,\ O)=R(A)$；
再由性质 2：$R(AB)=R((AB)^T)=R(B^TA^T)\le R(B^T)=R(B)$。故 $R(AB)\le\min\{R(A),R(B)\}$。

### 性质 8 的证明
设 $R(B)=r$，存在可逆阵 $P,Q$ 使 $B=P\begin{pmatrix}E_r&O\\O&O\end{pmatrix}Q$。记 $AP=(P_1,P_2)$（$P_1$ 为 $n\times r$ 矩阵），则
$$AB=AP\begin{pmatrix}E_r&O\\O&O\end{pmatrix}Q=(P_1,\ O)\,Q,\quad R(AB)=R(P_1)$$
由性质 1、4、5：$R(A)=R(AP)=R((P_1,P_2))\le R(P_1)+R(P_2)\le R(P_1)+n-r$，
即 $R(P_1)\ge R(A)+r-n$，所以 $R(AB)\ge R(A)+R(B)-n$。∎

### 例（幂等矩阵的秩）
设 $n$ 阶矩阵 $A$ 满足 $A^2=A$，证明 $R(A)+R(A-E)=n$。

**证明**：由 $A^2=A$ 得 $A(A-E)=O$，由性质 9 得 $R(A)+R(A-E)\le n$；
又 $A+(E-A)=E$，由性质 6 得 $R(A)+R(E-A)\ge R(E)=n$，即 $R(A)+R(A-E)\ge n$。
两式结合即得 $R(A)+R(A-E)=n$。∎

### 例（2017 年考研题，同第十讲例9）
设 $\alpha$ 为 $n$ 维列向量，$\alpha^T\alpha=1$，$A=E-\alpha\alpha^T$。证明 $R(A)<n$。
- 方法一：$A\alpha=0$（$\alpha\neq 0$），$Ax=0$ 有非零解 ⇒ $|A|=0$ ⇒ $R(A)<n$。
- 方法二：$A^2=A\Rightarrow A(A-E)=O\Rightarrow R(A)+R(A-E)\le n$，而 $A-E=\alpha\alpha^T$（$R=1$），故 $R(A)<n$。

### 例（学在西电 9.1：伴随矩阵的秩）
对 $n$ 阶矩阵 $A$：
1. 当 $R(A)=n$ 时，$R(A^*)=n$；
2. 当 $R(A)=n-1$ 时，$R(A^*)=1$；
3. 当 $R(A)<n-1$ 时，$R(A^*)=0$。

**(2) 的证明**：当 $R(A)=n-1$ 时，$|A|=0$，且 $A$ 有一个 $n-1$ 阶子式非零，故 $A^*\neq O$，$R(A^*)\ge 1$；
又 $AA^*=|A|E=O$，由性质 9 得 $R(A)+R(A^*)\le n$，即 $R(A^*)\le n-(n-1)=1$。
故 $R(A^*)=1$。∎

## 3.3 线性方程组的解

### 一、理论结果（定理）

**定理（齐次方程组有非零解的判定）**：$n$ 元齐次线性方程组 $A_{m\times n}x=0$ 有非零解的充分必要条件是 $R(A)<n$。

**推论 1**：$n$ 元齐次线性方程组 $A_{m\times n}x=0$ 只有零解的充分必要条件是系数矩阵的秩 $R(A)=n$。

**推论 2**：$n$ 元非齐次线性方程组 $A_{m\times n}x=b$（$B=(A,b)$ 为增广矩阵）：
1. 有唯一解的充要条件是 $R(A)=R(B)=n$；
2. 有无穷个解的充要条件是 $R(A)=R(B)<n$。

**定理（解的结构）**：方程组有解时，通解中含有 $n-r$ 个任意常数（其中 $r=R(A)$），即自由未知量个数为 $n-r$。

**解法**：
- 齐次方程组：系数矩阵化成行最简形矩阵，便可写出其通解。
- 非齐次方程组：增广矩阵化成行阶梯形矩阵判断是否有解；若有解，化成行最简形矩阵写出通解。

### 二、例题

#### 例1（齐次方程组求解）
求解齐次线性方程组
$$\begin{cases}x_1+2x_2+2x_3+x_4=0\\ 2x_1+x_2-2x_3-2x_4=0\\ x_1-x_2-4x_3-3x_4=0\end{cases}$$

**解**：$A=\begin{pmatrix}1&2&2&1\\2&1&-2&-2\\1&-1&-4&-3\end{pmatrix}\xrightarrow{r}\begin{pmatrix}1&0&-2&-5/3\\0&1&2&4/3\\0&0&0&0\end{pmatrix}$

$$\therefore \begin{cases}x_1=2x_3+\frac{5}{3}x_4\\ x_2=-2x_3-\frac{4}{3}x_4\end{cases}$$
令 $x_3=c_1,\ x_4=c_2$，通解为
$$\begin{pmatrix}x_1\\x_2\\x_3\\x_4\end{pmatrix}=c_1\begin{pmatrix}2\\-2\\1\\0\end{pmatrix}+c_2\begin{pmatrix}5/3\\-4/3\\0\\1\end{pmatrix}\quad(c_1,c_2\text{ 为任意实数})$$

#### 例2（非齐次方程组无解）
求解非齐次线性方程组
$$\begin{cases}x_1-2x_2+3x_3-x_4=1\\ 3x_1-x_2+5x_3-3x_4=2\\ 2x_1+x_2+2x_3-2x_4=3\end{cases}$$

**解**：对增广矩阵 $B$ 进行初等行变换：
$$B=\begin{pmatrix}1&-2&3&-1&1\\3&-1&5&-3&2\\2&1&2&-2&3\end{pmatrix}\sim\begin{pmatrix}1&-2&3&-1&1\\0&5&-4&0&-1\\0&0&0&0&2\end{pmatrix}$$
出现 $0=2$ 矛盾行，故 $R(A)=2\neq R(B)=3$，**方程组无解**。

#### 例3（非齐次方程组的通解）
求解非齐次方程组
$$\begin{cases}x_1-x_2-x_3+x_4=0\\ x_1-x_2+x_3-3x_4=1\\ x_1-x_2-2x_3+3x_4=-\tfrac12\end{cases}$$

**解**：$B=\begin{pmatrix}1&-1&-1&1&0\\1&-1&1&-3&1\\1&-1&-2&3&-\tfrac12\end{pmatrix}\sim\begin{pmatrix}1&-1&-1&1&0\\0&0&2&-4&1\\0&0&0&0&0\end{pmatrix}\sim\begin{pmatrix}1&-1&0&-1&\tfrac12\\0&0&1&-2&\tfrac12\\0&0&0&0&0\end{pmatrix}$

$R(A)=R(B)=2<4$，有无穷多解：
$$\begin{cases}x_1=x_2+x_4+\tfrac12\\ x_3=2x_4+\tfrac12\end{cases}$$
令 $x_2=c_1,\ x_4=c_2$，通解为
$$\begin{pmatrix}x_1\\x_2\\x_3\\x_4\end{pmatrix}=c_1\begin{pmatrix}1\\1\\0\\0\end{pmatrix}+c_2\begin{pmatrix}1\\0\\2\\1\end{pmatrix}+\begin{pmatrix}1/2\\0\\1/2\\0\end{pmatrix}\quad(c_1,c_2\text{ 为任意实数})$$

#### 例4（含参数 λ 的讨论题）
$\lambda$ 取何值时，方程组
$$\begin{cases}\lambda x_1+x_2+x_3=1\\ x_1+\lambda x_2+x_3=\lambda\\ x_1+x_2+\lambda x_3=\lambda\end{cases}$$
无解？有唯一解？有无穷多解？并求通解。

**解**：对增广矩阵 $B=(A,b)$ 作初等行变换：
$$B=\begin{pmatrix}\lambda&1&1&1\\1&\lambda&1&\lambda\\1&1&\lambda&\lambda\end{pmatrix}\sim\begin{pmatrix}1&1&\lambda&\lambda^2\\0&\lambda-1&1-\lambda&\lambda-\lambda^2\\0&0&(1-\lambda)(2+\lambda)&(1-\lambda)(1+\lambda)^2\end{pmatrix}$$

**(1) 当 $\lambda=1$**：$B\sim\begin{pmatrix}1&1&1&1\\0&0&0&0\\0&0&0&0\end{pmatrix}$，$R(A)=R(B)=1<3$，有无穷多解：
$$\begin{cases}x_1=1-c_1-c_2\\ x_2=c_1\\ x_3=c_2\end{cases}\quad(c_1,c_2\text{ 为任意实数})$$
即 $x=(1,0,0)^T+c_1(-1,1,0)^T+c_2(-1,0,1)^T$。

**(2) 当 $\lambda\neq 1$ 且 $\lambda\neq -2$**：$R(A)=R(B)=3$，有**唯一解**：
$$x_1=-\frac{\lambda+1}{\lambda+2},\quad x_2=\frac{1}{\lambda+2},\quad x_3=\frac{(\lambda+1)^2}{\lambda+2}$$

**(3) 当 $\lambda=-2$**：$B\sim\begin{pmatrix}1&1&-2&4\\0&1&-1&2\\0&0&0&1\end{pmatrix}$，$R(A)\neq R(B)$，**无解**。

### 三、小结（齐次 vs 非齐次）

| 方程组 | 条件 | 结论 |
|---|---|---|
| $Ax=0$ | $R(A)<n$ | 有非零解（基础解系含 $n-R(A)$ 个向量） |
| $Ax=0$ | $R(A)=n$ | 只有零解 |
| $Ax=b$ | $R(A)=R(A,b)=n$ | 唯一解 |
| $Ax=b$ | $R(A)=R(A,b)=r<n$ | 无穷多解（通解 = 特解 + 导出组通解） |
| $Ax=b$ | $R(A)<R(A,b)$ | 无解 |

> 第 25–28 页为"学在西电 9.2–9.5"随堂测验（截图形式），第 2–3 页为秩的性质"顺口溜"总结（图片形式），未逐条转录。
