# Line Integrals: Quick Revision

## Line Integrals

We start with a plane curve $C$ given by the parametric equations
$$x = x(t) \quad y = y(t) \quad a \leq t \leq b \tag{1}$$
or, equivalently, by the vector equation $\vec{r}(t) = x(t) \hat{i} + y(t) \hat{j}$, and we assume smooth curve.

**Definition** If $f$ is defined on a smooth curve $C$ given by the above parametrization, then the **line integral of $f$ along $C$** is
$$\int_{C} f(x, y) ds = \lim_{n \to \infty} \sum_{i = 1}^{n} f(x_i^{*}, y_i^{*}) \Delta s_i \tag{2}$$
if this limit exists.

We know that the length of $C$ is,
$$L = \int_{a}^{b} \sqrt{ \left( \frac{dx}{dt} \right)^2 + \left( \frac{dy}{dt} \right)^2} \, dt$$
In the same way, we see that line integral in $(2)$ can be evaluated as:
$$\int_{C} f(x, y) ds = \int_{a}^{b} f(x(t), y(t)) \sqrt{ \left( \frac{dx}{dt} \right)^2 + \left( \frac{dy}{dt} \right)^2} \, dt \tag{3}$$

---
## Line Integrals of Vector Fields

**Definition** Let $\vec{F}$ be a continuous vector field defined on a smooth curve $C$ given by a vector function $\vec{r}(t), a \leq t \leq b$. Then the **line integral of $\vec{F}$ along $C$** is
$$\int_{C} \vec{F} \cdot d \vec{r} = \int_{a}^{b} \vec{F}(\vec{r}(t)) \cdot \vec{r'}(t) dt = \int_{C} \vec{F} \cdot \vec{T} ds$$

---
## The Fundamental Theorem for Line Integrals

**Theorem.** Let $C$ be a smooth curve given by the vector function $\vec{r}(t), a \leq t \leq b$. Let $f$ be a differentiable function of two or three variables whose gradient vector $\nabla f$ is continuous on $C$. Then
$$\int_{C} \nabla f \cdot d \vec{r} = f(\vec{r}(b)) - f(\vec{r}(a))$$
**Proof.** Using definition, we have,
$$\begin{align*}
\int_{C} \nabla f \cdot d \vec{r} &= \int_{a}^{b} \nabla f(\vec{r}(t)) \cdot \vec{r'}(t) \, dt \\
&= \int_{a}^{b} \left( \frac{\partial f}{\partial x} \frac{dx}{dt} + \frac{\partial f}{\partial y} \frac{dy}{dt} + \frac{\partial f}{\partial z} \frac{dz}{dt}\right) \, dt \\
&= \int_{a}^{b} \frac{d}{dt} f(\vec{r}(t)) \, dt \\
&= f(\vec{r}(b)) - f(\vec{r}(a))
\end{align*}$$
The last step follows from the Fundamental Theorem of Calculus.

## Independence of Path

**Theorem.** $\int_{C} \vec{F} \cdot d \vec{r}$ is independent of path in $D$ if and only if $\int_{C} \vec{F} \cdot d \vec{r} = 0$ for every closed path $C$ in $D$.

**Theorem.** If $\vec{F}(x, y) = P(x, y) \hat{i} + Q(x, y) \hat{j}$ is a vector field on an open simply-connected region $D$. Suppose that $P$ and $Q$ have continuous first-order partial derivatives on a domain $D$, then throughout $D$ we have
$$\frac{\partial P}{\partial y} = \frac{\partial Q}{\partial x}$$
Then $\vec{F}$ is conservative.

---
