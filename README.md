# General Definitions and Examples of Infinite Limits

## 1. Limits as \(x\to+\infty\)

### 1.1. Finite Limit

**Definition**

\[
\lim_{x\to+\infty}f(x)=L
\]

if and only if

\[
\forall\varepsilon>0,\ \exists K>0
\text{ such that }
x>K\implies |f(x)-L|<\varepsilon.
\]

**Example**

\[
\lim_{x\to+\infty}\frac{1}{x}=0.
\]

**Proof**

Let \(\varepsilon>0\) be given. Choose

\[
K=\frac{1}{\varepsilon}.
\]

Then, whenever \(x>K\),

\[
\left|\frac{1}{x}-0\right|
=\frac{1}{x}<\varepsilon.
\]

Therefore,

\[
\boxed{\lim_{x\to+\infty}\frac{1}{x}=0.}
\]

### 1.2. Positive Infinite Limit

**Definition**

\[
\lim_{x\to+\infty}f(x)=+\infty
\]

if and only if

\[
\forall M>0,\ \exists K>0
\text{ such that }
x>K\implies f(x)>M.
\]

**Example**

\[
\lim_{x\to+\infty}x^2=+\infty.
\]

**Proof**

Let \(M>0\) be given. Choose

\[
K=\sqrt{M}.
\]

Then, whenever \(x>K\),

\[
x^2>M.
\]

Therefore,

\[
\boxed{\lim_{x\to+\infty}x^2=+\infty.}
\]

### 1.3. Negative Infinite Limit

**Definition**

\[
\lim_{x\to+\infty}f(x)=-\infty
\]

if and only if

\[
\forall M>0,\ \exists K>0
\text{ such that }
x>K\implies f(x)<-M.
\]

**Example**

\[
\lim_{x\to+\infty}(-x^2)=-\infty.
\]

**Proof**

Let \(M>0\) be given. Choose

\[
K=\sqrt{M}.
\]

Then, whenever \(x>K\),

\[
x^2>M
\]

and consequently,

\[
-x^2<-M.
\]

Therefore,

\[
\boxed{\lim_{x\to+\infty}(-x^2)=-\infty.}
\]

---

## 2. Limits as \(x\to-\infty\)

### 2.1. Finite Limit

**Definition**

\[
\lim_{x\to-\infty}f(x)=L
\]

if and only if

\[
\forall\varepsilon>0,\ \exists K<0
\text{ such that }
x<K\implies |f(x)-L|<\varepsilon.
\]

**Example**

\[
\lim_{x\to-\infty}\frac{1}{x}=0.
\]

**Proof**

Let \(\varepsilon>0\) be given. Choose

\[
K=-\frac{1}{\varepsilon}.
\]

Then, whenever \(x<K\),

\[
|x|>\frac{1}{\varepsilon}.
\]

Hence,

\[
\left|\frac{1}{x}-0\right|
=\frac{1}{|x|}<\varepsilon.
\]

Therefore,

\[
\boxed{\lim_{x\to-\infty}\frac{1}{x}=0.}
\]

### 2.2. Positive Infinite Limit

**Definition**

\[
\lim_{x\to-\infty}f(x)=+\infty
\]

if and only if

\[
\forall M>0,\ \exists K<0
\text{ such that }
x<K\implies f(x)>M.
\]

**Example**

\[
\lim_{x\to-\infty}x^2=+\infty.
\]

**Proof**

Let \(M>0\) be given. Choose

\[
K=-\sqrt{M}.
\]

Then, whenever \(x<K\),

\[
x<-\sqrt{M}
\]

and therefore,

\[
x^2>M.
\]

Thus,

\[
\boxed{\lim_{x\to-\infty}x^2=+\infty.}
\]

### 2.3. Negative Infinite Limit

**Definition**

\[
\lim_{x\to-\infty}f(x)=-\infty
\]

if and only if

\[
\forall M>0,\ \exists K<0
\text{ such that }
x<K\implies f(x)<-M.
\]

**Example**

\[
\lim_{x\to-\infty}x^3=-\infty.
\]

**Proof**

Let \(M>0\) be given. Choose

\[
K=-\sqrt[3]{M}.
\]

Then, whenever \(x<K\),

\[
x^3<-M.
\]

Therefore,

\[
\boxed{\lim_{x\to-\infty}x^3=-\infty.}
\]

---

## 3. Infinite Limits at a Finite Point

Let \(a\in\mathbb{R}\).

### 3.1. Right-Hand Limit Equal to Positive Infinity

**Definition**

\[
\lim_{x\to a^+}f(x)=+\infty
\]

if and only if

\[
\forall M>0,\ \exists\delta>0
\text{ such that }
0<x-a<\delta\implies f(x)>M.
\]

**Example**

\[
\lim_{x\to0^+}\frac{1}{x}=+\infty.
\]

**Proof**

Let \(M>0\) be given. Choose

\[
\delta=\frac{1}{M}.
\]

Then, whenever \(0<x<\delta\),

\[
\frac{1}{x}>M.
\]

Therefore,

\[
\boxed{\lim_{x\to0^+}\frac{1}{x}=+\infty.}
\]

### 3.2. Right-Hand Limit Equal to Negative Infinity

**Definition**

\[
\lim_{x\to a^+}f(x)=-\infty
\]

if and only if

\[
\forall M>0,\ \exists\delta>0
\text{ such that }
0<x-a<\delta\implies f(x)<-M.
\]

**Example**

\[
\lim_{x\to0^+}-\frac{1}{x}=-\infty.
\]

**Proof**

Let \(M>0\) be given. Choose

\[
\delta=\frac{1}{M}.
\]

Then, whenever \(0<x<\delta\),

\[
-\frac{1}{x}<-M.
\]

Therefore,

\[
\boxed{\lim_{x\to0^+}-\frac{1}{x}=-\infty.}
\]

### 3.3. Left-Hand Limit Equal to Positive Infinity

**Definition**

\[
\lim_{x\to a^-}f(x)=+\infty
\]

if and only if

\[
\forall M>0,\ \exists\delta>0
\text{ such that }
0<a-x<\delta\implies f(x)>M.
\]

**Example**

\[
\lim_{x\to0^-}-\frac{1}{x}=+\infty.
\]

**Proof**

Let \(M>0\) be given. Choose

\[
\delta=\frac{1}{M}.
\]

Then, whenever \(-\delta<x<0\),

\[
0<-x<\delta.
\]

Consequently,

\[
-\frac{1}{x}=\frac{1}{-x}>M.
\]

Therefore,

\[
\boxed{\lim_{x\to0^-}-\frac{1}{x}=+\infty.}
\]

### 3.4. Left-Hand Limit Equal to Negative Infinity

**Definition**

\[
\lim_{x\to a^-}f(x)=-\infty
\]

if and only if

\[
\forall M>0,\ \exists\delta>0
\text{ such that }
0<a-x<\delta\implies f(x)<-M.
\]

**Example**

\[
\lim_{x\to0^-}\frac{1}{x}=-\infty.
\]

**Proof**

Let \(M>0\) be given. Choose

\[
\delta=\frac{1}{M}.
\]

Then, whenever \(-\delta<x<0\),

\[
\frac{1}{x}<-M.
\]

Therefore,

\[
\boxed{\lim_{x\to0^-}\frac{1}{x}=-\infty.}
\]

---

## References

Bartle, R. G., \& Sherbert, D. R. (2011). *Introduction to Real Analysis* (4th ed.). John Wiley \& Sons.

Relevant topics: Limits of Functions, Infinite Limits, and Limits at Infinity.
