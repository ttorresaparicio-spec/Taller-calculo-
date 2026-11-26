## Desarrollo de la integral de línea

### 1. Tramo OA

$$
y=-2\sqrt{2}x^{1/2}
$$

$$
dy=-\sqrt{2}x^{-1/2}dx
$$

Sustituyendo en la integral:

$$
T_{OA}=\int_0^2
\left(x^2-2x(-2\sqrt{2}x^{1/2})\right)dx
+\left(x^2(-2\sqrt{2}x^{1/2})+3\right)
(-\sqrt{2}x^{-1/2})dx
$$

Simplificando:

$$
T_{OA}=\int_0^2
\left(x^2+4\sqrt{2}x^{3/2}
+4x^2-3\sqrt{2}x^{-1/2}\right)dx
$$

$$
T_{OA}=\int_0^2
\left(5x^2+4\sqrt{2}x^{3/2}
-3\sqrt{2}x^{-1/2}\right)dx
$$

Integrando:

$$
T_{OA}=\left[
\frac{5x^3}{3}
+\frac{8\sqrt{2}}{5}x^{5/2}
-6\sqrt{2}x^{1/2}
\right]_0^2
$$

Evaluando:

$$
T_{OA}=\frac{40}{3}
+\frac{8\sqrt{2}}{5}(2^{5/2})
-6\sqrt{2}(2^{1/2})
$$

$$
T_{OA}=\frac{40}{3}+\frac{64}{5}-12
$$

$$
\boxed{T_{OA}=\frac{212}{15}}
$$

---

### 2. Tramo AB

$$
x=2,\qquad dx=0
$$

Se determinan los límites de integración:

$$
y^2=8x
$$

$$
y^2=8(2)=16
$$

$$
y=\pm4
$$

Sustituyendo en la integral:

$$
T_{AB}=\int_{-4}^{4}(4y+3)dy
$$

Integrando:

$$
T_{AB}=\left[2y^2+3y\right]_{-4}^{4}
$$

Evaluando:

$$
T_{AB}=(32+12)-(32-12)
$$

$$
\boxed{T_{AB}=24}
$$

---

### 3. Tramo BO

$$
y=2\sqrt{2}x^{1/2}
$$

$$
dy=\sqrt{2}x^{-1/2}dx
$$

Sustituyendo en la integral:

$$
T_{BO}=\int_2^0
\left(x^2-2x(2\sqrt{2}x^{1/2})\right)dx
+\left(x^2(2\sqrt{2}x^{1/2})+3\right)
(\sqrt{2}x^{-1/2})dx
$$

Simplificando:

$$
T_{BO}=\int_2^0
\left(x^2-4\sqrt{2}x^{3/2}
+4x^2+3\sqrt{2}x^{-1/2}\right)dx
$$

$$
T_{BO}=\int_2^0
\left(5x^2-4\sqrt{2}x^{3/2}
+3\sqrt{2}x^{-1/2}\right)dx
$$

Integrando:

$$
T_{BO}=\left[
\frac{5x^3}{3}
-\frac{8\sqrt{2}}{5}x^{5/2}
+6\sqrt{2}x^{1/2}
\right]_2^0
$$

Evaluando:

$$
T_{BO}=-\left(
\frac{40}{3}-\frac{64}{5}+12
\right)
$$

$$
\boxed{T_{BO}=-\frac{188}{15}}
$$
