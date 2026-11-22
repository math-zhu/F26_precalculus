# Homework 9 Solutions

Based on [Lecture 9: Complex Numbers and the Geometry of Multiplication](../Notes/N9.md).

Angles without a degree symbol are in radians, and $k\in\mathbb Z$ means that
$k$ is any integer.

## Section 1: The Imaginary Unit

**Exercise 1.** Write each number in the form $a+bi$:
$\sqrt{-49}$, $\sqrt{-12}$, $4-\sqrt{-18}$, and
$\bigl(6+\sqrt{-20}\bigr)/2$.

**Solution.** Rewrite $\sqrt{-c}=i\sqrt c$ first, then simplify:
$$
\sqrt{-49}=i\sqrt{49}=\boxed{7i},
\qquad
\sqrt{-12}=i\sqrt{12}=\boxed{2\sqrt3\,i},
$$
$$
4-\sqrt{-18}=4-i\sqrt{18}=\boxed{4-3\sqrt2\,i},
$$
$$
\frac{6+\sqrt{-20}}2=\frac{6+2\sqrt5\,i}2=\boxed{3+\sqrt5\,i}.
$$

**Exercise 2.** Evaluate $i^7$, $i^{20}$, $i^{37}$, and $i^{2027}$.
Then show that $i^n+i^{n+1}+i^{n+2}+i^{n+3}=0$ for every positive
integer $n$.

**Solution.** Divide the exponent by $4$ and keep the remainder:
$$
i^7=i^{4+3}=i^3=\boxed{-i},\qquad
i^{20}=\left(i^4\right)^5=\boxed1,\qquad
i^{37}=\left(i^4\right)^9i=\boxed{i},
$$
and, since $2027=4\cdot506+3$,
$$
i^{2027}=\left(i^4\right)^{506}i^3=\boxed{-i}.
$$
For the sum, factor out $i^n$ and use $i^2=-1$, $i^3=-i$:
$$
i^n+i^{n+1}+i^{n+2}+i^{n+3}=i^n\left(1+i+i^2+i^3\right)
=i^n(1+i-1-i)=i^n\cdot0=0.
$$

**Exercise 3.** Compute $\sqrt{-2}\,\sqrt{-8}$ and
$\sqrt{-2}\,\sqrt{8}$. Compare them with $\sqrt{(-2)(-8)}$ and
$\sqrt{(-2)\cdot8}$. In which case does the product rule for square
roots survive?

**Solution.** Rewrite each negative root with $i$ before multiplying.

- Both negative: $\sqrt{-2}\,\sqrt{-8}=(i\sqrt2)(i\cdot2\sqrt2)=2\sqrt2\cdot\sqrt2\,i^2
  =4i^2=\boxed{-4}$, but $\sqrt{(-2)(-8)}=\sqrt{16}=4$. The two differ,
  so the rule **fails**.
- One negative: $\sqrt{-2}\,\sqrt8=(i\sqrt2)(2\sqrt2)=4i$, and
  $\sqrt{(-2)\cdot8}=\sqrt{-16}=i\sqrt{16}=4i$. These agree, so the rule
  **survives** when at most one of the numbers is negative.

**Exercise 4.** Find real numbers $x$ and $y$ such that
$(x+2y)+(x-y)i=7+i$.

**Solution.** Equating real parts and imaginary parts gives two real equations:
$$
x+2y=7,\qquad x-y=1.
$$
Subtracting the second from the first gives $3y=6$, so $y=2$ and then
$x=1+y=3$. Thus $\boxed{x=3,\ y=2}$. Check: $(3+4)+(3-2)i=7+i$.

## Section 2: The Complex Plane, Addition, and Subtraction

**Exercise 5.** Let $z=5-2i$ and $w=-1+4i$. Compute $z+w$, $z-w$,
and $2z-3w$. Plot $z$, $w$, and $z+w$, and check the parallelogram
rule.

**Solution.** Work part by part:
$$
z+w=(5-1)+(-2+4)i=\boxed{4+2i},
\qquad
z-w=(5+1)+(-2-4)i=\boxed{6-6i},
$$
$$
2z-3w=(10-4i)-(-3+12i)=(10+3)+(-4-12)i=\boxed{13-16i}.
$$

![The points z equals 5 minus 2i, w equals minus 1 plus 4i, and z plus w equals 4 plus 2i, at equal scale on both axes, with arrows from the origin; the four points 0, z, z plus w, and w are the vertices of a parallelogram](figures/HW9-fig-ex05-parallelogram.svg){width=386px}

Parallelogram check: the sides from $0$ to $z$ and from $w$ to $z+w$ are
both the arrow $(5,-2)$, since $(z+w)-w=z$. The sides from $0$ to $w$ and
from $z$ to $z+w$ are both the arrow $(-1,4)$. Opposite sides are
parallel and equal, so $0$, $z$, $z+w$, $w$ form a parallelogram, and
$z+w=(4,2)$ is the far vertex.

**Exercise 6.** Find $\lvert-5+12i\rvert$, $|2-2i|$, and
$\lvert-7i\rvert$. Then find the distance between $1+i$ and $4-3i$.

**Solution.**
$$
\lvert-5+12i\rvert=\sqrt{25+144}=\sqrt{169}=\boxed{13},
\qquad
|2-2i|=\sqrt{4+4}=\boxed{2\sqrt2},
\qquad
\lvert-7i\rvert=\sqrt{0+49}=\boxed7.
$$
The distance between $1+i$ and $4-3i$ is
$$
\bigl|(1+i)-(4-3i)\bigr|=|-3+4i|=\sqrt{9+16}=\boxed5.
$$

**Exercise 7.** Describe each set of points in the plane. Justify your
answer by writing $z=x+yi$.
(a) $|z-2i|=3$. (b) $|z-1|=|z+1|$.

**Solution.**
(a) Here $z-2i=x+(y-2)i$, so
$$
\sqrt{x^2+(y-2)^2}=3
\quad\Longleftrightarrow\quad
x^2+(y-2)^2=9 .
$$
This is the **circle with center $(0,2)$ and radius $3$**.

(b) Here $z-1=(x-1)+yi$ and $z+1=(x+1)+yi$, so
$$
\sqrt{(x-1)^2+y^2}=\sqrt{(x+1)^2+y^2}.
$$
Squaring both sides, $(x-1)^2+y^2=(x+1)^2+y^2$, that is,
$x^2-2x+1=x^2+2x+1$, so $-2x=2x$ and $x=0$. The set is the **imaginary
axis** (the line $x=0$). It is the perpendicular bisector of the segment
from $-1$ to $1$: the points equidistant from $1$ and $-1$.

## Section 3: Multiplication

**Exercise 8.** Write in the form $a+bi$: $(4-3i)(2+5i)$, $(1-i)^2$,
$(2+i)^3$, and $(\sqrt3+i)(\sqrt3-i)$.

**Solution.** Expand and replace $i^2$ by $-1$.
$$
(4-3i)(2+5i)=8+20i-6i-15i^2=8+14i+15=\boxed{23+14i},
$$
$$
(1-i)^2=1-2i+i^2=\boxed{-2i}.
$$
For the cube, first $(2+i)^2=4+4i+i^2=3+4i$, then
$$
(2+i)^3=(3+4i)(2+i)=6+3i+8i+4i^2=\boxed{2+11i}.
$$
Finally,
$$
(\sqrt3+i)(\sqrt3-i)=3-i^2=3+1=\boxed4.
$$

**Exercise 9.** Compute $-i(a+bi)$ and describe how the point $(a,b)$
moves. Use this to rotate the point $(5,2)$ a quarter turn
**clockwise** about the origin.

**Solution.**
$$
-i(a+bi)=-ai-bi^2=b-ai,
$$
so $(a,b)$ moves to $(b,-a)$. Multiplication by $-i$ is the inverse of
multiplication by $i$ (since $(-i)(i)=1$), so it is a quarter turn
**clockwise**. For $(5,2)$ we get $a=5$, $b=2$, and the image is
$\boxed{(2,-5)}$. Check: both points are at distance $\sqrt{29}$ from
$0$, and the dot product is $5\cdot2+2\cdot(-5)=0$, so the arrows are
perpendicular.

**Exercise 10.** Let $z=a+bi$ and $w=c+di$. Prove
$\overline{zw}=\overline z\;\overline w$ by computing both sides.

**Proof.** Since $zw=(ac-bd)+(ad+bc)i$, the left side is
$$
\overline{zw}=(ac-bd)-(ad+bc)i.
$$
For the right side, $\overline z=a-bi$ and $\overline w=c-di$, so
$$
\overline z\;\overline w=(a-bi)(c-di)=ac-adi-bci+bdi^2
=(ac-bd)-(ad+bc)i.
$$
The two sides are equal. $\square$

**Exercise 11.** Find all complex numbers $z=x+yi$ with
$z^2=-3+4i$. Equate real and imaginary parts to obtain two real
equations for $x$ and $y$.

**Solution.** Since $z^2=(x^2-y^2)+2xy\,i$, the equation $z^2=-3+4i$ gives
$$
x^2-y^2=-3,\qquad 2xy=4.
$$
The second equation gives $xy=2$, so $x\ne0$ and $y=2/x$. Substituting,
$$
x^2-\frac4{x^2}=-3
\;\Longrightarrow\;
x^4+3x^2-4=0
\;\Longrightarrow\;
(x^2+4)(x^2-1)=0 .
$$
Since $x$ is real, $x^2+4>0$, so $x^2=1$ and $x=\pm1$. Then $y=2/x=\pm2$
with the same sign as $x$:
$$
\boxed{z=1+2i\quad\text{or}\quad z=-1-2i}.
$$
Check: $(1+2i)^2=1+4i+4i^2=-3+4i$, and $(-1-2i)^2=(1+2i)^2$ is the same.

## Section 4: Division

**Exercise 12.** Write in the form $a+bi$:
$$
\frac5{2-i},\qquad \frac{2+3i}{i},\qquad \frac{1+i}{1-i},\qquad
\frac{10+5i}{3+4i}.
$$

**Solution.** Multiply the numerator and denominator by the conjugate of the
denominator.
$$
\frac5{2-i}=\frac{5(2+i)}{(2-i)(2+i)}=\frac{10+5i}{5}=\boxed{2+i}.
$$
$$
\frac{2+3i}{i}=\frac{(2+3i)(-i)}{i(-i)}=\frac{-2i-3i^2}{1}=\boxed{3-2i}.
$$
$$
\frac{1+i}{1-i}=\frac{(1+i)(1+i)}{(1-i)(1+i)}=\frac{1+2i+i^2}{1+1}
=\frac{2i}{2}=\boxed{i}.
$$
$$
\frac{10+5i}{3+4i}=\frac{(10+5i)(3-4i)}{(3+4i)(3-4i)}
=\frac{30-40i+15i-20i^2}{9+16}=\frac{50-25i}{25}=\boxed{2-i}.
$$
Check the last one: $(2-i)(3+4i)=6+8i-3i-4i^2=10+5i$.

**Exercise 13.** Show that $1/z=\overline z$ whenever $|z|=1$. Use
this to write $1/(\cos\theta+i\sin\theta)$ in the form $a+bi$.

**Solution.** For $z\ne0$, $1/z=\overline z/|z|^2$. When $|z|=1$, the
denominator is $1$, so $1/z=\overline z$. Since
$|\cos\theta+i\sin\theta|=\sqrt{\cos^2\theta+\sin^2\theta}=1$,
$$
\frac1{\cos\theta+i\sin\theta}=\overline{\cos\theta+i\sin\theta}
=\boxed{\cos\theta-i\sin\theta}.
$$
Check: $(\cos\theta+i\sin\theta)(\cos\theta-i\sin\theta)=\cos^2\theta+\sin^2\theta=1$.

**Exercise 14.** Solve $(2+i)z-3=4i$ for $z$, and check your answer.

**Solution.** Add $3$ and divide:
$$
z=\frac{3+4i}{2+i}=\frac{(3+4i)(2-i)}{(2+i)(2-i)}
=\frac{6-3i+8i-4i^2}{4+1}=\frac{10+5i}5=\boxed{2+i}.
$$
Check: $(2+i)(2+i)=4+4i+i^2=3+4i$, and $3+4i-3=4i$.

## Section 5: Quadratic Equations

**Exercise 15.** Solve by completing the square:
$x^2+6x+10=0$ and $2x^2-2x+5=0$.

**Solution.** For the first equation,
$$
x^2+6x+9=-1,\qquad (x+3)^2=-1,\qquad x+3=\pm i,
\qquad\boxed{x=-3\pm i}.
$$
For the second, divide by $2$ first:
$$
x^2-x=-\frac52,\qquad
x^2-x+\frac14=-\frac52+\frac14=-\frac94,
\qquad \left(x-\frac12\right)^2=-\frac94,
$$
so $x-\frac12=\pm\frac32i$ and
$$
\boxed{x=\frac12\pm\frac32\,i}.
$$
Check $x=-3+i$: $(-3+i)^2=9-6i-1=8-6i$, and
$(8-6i)+6(-3+i)+10=(8-18+10)+(-6+6)i=0$.

**Exercise 16.** Solve $x^2+x+1=0$ with the quadratic formula. Plot
both solutions in the complex plane and find their moduli.

**Solution.** Here $a=b=c=1$, so $\Delta=1-4=-3<0$ and
$$
x=\frac{-1\pm\sqrt{-3}}2=\boxed{-\frac12\pm\frac{\sqrt3}2\,i}.
$$
Each solution has modulus
$$
\sqrt{\left(-\frac12\right)^2+\left(\frac{\sqrt3}2\right)^2}
=\sqrt{\frac14+\frac34}=\boxed1,
$$
so both lie on the unit circle. They are conjugates, as expected.

![The two solutions minus one half plus and minus square root of 3 over 2 times i, at equal scale on both axes, plotted as points on the dotted unit circle in the complex plane](figures/HW9-fig-ex16-quadratic-roots.svg){width=346px}

**Exercise 17.** Find a quadratic equation $x^2+bx+c=0$ with real
coefficients that has $3-2i$ as a solution. What is the other
solution?

**Solution.** Non-real roots of a real polynomial come in conjugate pairs,
so the other solution is $\boxed{3+2i}$. Then
$$
b=-(r_1+r_2)=-6,\qquad c=r_1r_2=(3-2i)(3+2i)=9+4=13,
$$
so the equation is $\boxed{x^2-6x+13=0}$. Check: $(3-2i)^2=9-12i-4=5-12i$, and
$$
(5-12i)-6(3-2i)+13=(5-18+13)+(-12+12)i=0.
$$

**Exercise 18.** Factor $x^4-16$ completely into linear factors over
$\mathbb C$, and list all four solutions of $x^4=16$.

**Solution.** Factor with the difference of squares twice, then use
$x^2+4=(x-2i)(x+2i)$ (since $(x-2i)(x+2i)=x^2-4i^2=x^2+4$):
$$
x^4-16=(x^2-4)(x^2+4)=\boxed{(x-2)(x+2)(x-2i)(x+2i)}.
$$
The four solutions of $x^4=16$ are $\boxed{x=2,\ -2,\ 2i,\ -2i}$.

## Section 6: Polar Form

**Exercise 19.** Write in polar form with $0\le\theta<2\pi$:
$1-i$, $-2\sqrt3+2i$, $-4$, and $3i$.

**Solution.**

- $1-i$: $r=\sqrt{1+1}=\sqrt2$, $\cos\theta=1/\sqrt2$, $\sin\theta=-1/\sqrt2$,
  so $\theta$ is in quadrant IV and $\theta=7\pi/4$:
  $$
  1-i=\boxed{\sqrt2\left(\cos\frac{7\pi}4+i\sin\frac{7\pi}4\right)}.
  $$
- $-2\sqrt3+2i$: $r=\sqrt{12+4}=4$, $\cos\theta=-\sqrt3/2$, $\sin\theta=1/2$,
  so $\theta=5\pi/6$ (quadrant II):
  $$
  -2\sqrt3+2i=\boxed{4\left(\cos\frac{5\pi}6+i\sin\frac{5\pi}6\right)}.
  $$
- $-4$: $r=4$, $\cos\theta=-1$, $\sin\theta=0$, so $\theta=\pi$:
  $-4=\boxed{4(\cos\pi+i\sin\pi)}$.
- $3i$: $r=3$, $\cos\theta=0$, $\sin\theta=1$, so $\theta=\pi/2$:
  $3i=\boxed{3\left(\cos\frac\pi2+i\sin\frac\pi2\right)}$.

**Exercise 20.** Write in the form $a+bi$:
$2\bigl(\cos(3\pi/4)+i\sin(3\pi/4)\bigr)$ and
$10\bigl(\cos(-\pi/3)+i\sin(-\pi/3)\bigr)$.

**Solution.** Since $\cos(3\pi/4)=-\sqrt2/2$ and $\sin(3\pi/4)=\sqrt2/2$,
$$
2\left(-\frac{\sqrt2}2+\frac{\sqrt2}2i\right)=\boxed{-\sqrt2+\sqrt2\,i}.
$$
Since $\cos(-\pi/3)=1/2$ and $\sin(-\pi/3)=-\sqrt3/2$,
$$
10\left(\frac12-\frac{\sqrt3}2i\right)=\boxed{5-5\sqrt3\,i}.
$$

**Exercise 21.** Write $-4-3i$ in polar form. Which of
$\arctan(3/4)$ and $\arctan(3/4)+\pi$ is an argument? Which complex
number of modulus $5$ has the other angle as its argument?

**Solution.** We have $r=\sqrt{16+9}=5$, $\cos\theta=-4/5$, and
$\sin\theta=-3/5$, so $\theta$ is in quadrant III. Because $a=-4<0$, the
quadrant rule gives $\theta=\arctan\frac{-3}{-4}+\pi=\arctan\frac34+\pi\approx3.785$:
$$
-4-3i=\boxed{5\left(\cos\theta+i\sin\theta\right),\qquad
\theta=\arctan\tfrac34+\pi}.
$$
So $\arctan(3/4)+\pi$ is the argument. The angle $\arctan(3/4)\approx0.6435$ is in
quadrant I with $\cos=4/5$ and $\sin=3/5$, so it is the argument of
$5\left(\frac45+\frac35i\right)=\boxed{4+3i}$. (The point $4+3i$ is the
reflection of $-4-3i$ through the origin; the angles differ by $\pi$.)
Using $\arctan(3/4)$ alone for $-4-3i$ would place the number in the wrong
quadrant, since $\cos$ and $\sin$ would both have the wrong sign.

**Exercise 22.** If $z=r(\cos\theta+i\sin\theta)$, write
$\overline z$ and $-z$ in polar form. Describe each geometrically.

**Solution.** Since $\cos(-\theta)=\cos\theta$ and $\sin(-\theta)=-\sin\theta$,
$$
\overline z=r(\cos\theta-i\sin\theta)=\boxed{r\bigl(\cos(-\theta)+i\sin(-\theta)\bigr)}.
$$
It has the same modulus and the opposite argument: it is the reflection
of $z$ across the real axis. Since $\cos(\theta+\pi)=-\cos\theta$ and
$\sin(\theta+\pi)=-\sin\theta$,
$$
-z=\boxed{r\bigl(\cos(\theta+\pi)+i\sin(\theta+\pi)\bigr)}.
$$
It has the same modulus and the argument increased by $\pi$: it is the
half turn of $z$ about $0$ (reflection through the origin).

## Section 7: The Geometric Meaning of Multiplication

**Exercise 23.** Let $z=3\bigl(\cos\frac{2\pi}9+i\sin\frac{2\pi}9\bigr)$
and $w=2\bigl(\cos\frac\pi9+i\sin\frac\pi9\bigr)$. Find $zw$ and $z/w$
in polar form, and write $zw$ in the form $a+bi$.

**Solution.** Multiply the moduli and add the angles; divide the moduli
and subtract the angles:
$$
zw=\boxed{6\left(\cos\frac{3\pi}9+i\sin\frac{3\pi}9\right)
=6\left(\cos\frac\pi3+i\sin\frac\pi3\right)},
$$
$$
\frac zw=\boxed{\frac32\left(\cos\frac\pi9+i\sin\frac\pi9\right)}.
$$
Since $\cos\frac\pi3=\frac12$ and $\sin\frac\pi3=\frac{\sqrt3}2$,
$$
zw=6\left(\frac12+\frac{\sqrt3}2i\right)=\boxed{3+3\sqrt3\,i}.
$$
Check: $|3+3\sqrt3\,i|=\sqrt{9+27}=6=|z|\,|w|$.

**Exercise 24.** Compute $(1+\sqrt3\,i)(1+i)$ directly and in polar
form. Use the two answers to find exact values of $\cos(7\pi/12)$ and
$\sin(7\pi/12)$.

**Solution.** Directly,
$$
(1+\sqrt3\,i)(1+i)=1+i+\sqrt3\,i+\sqrt3\,i^2=(1-\sqrt3)+(1+\sqrt3)i.
$$
In polar form, $1+\sqrt3\,i=2\bigl(\cos\frac\pi3+i\sin\frac\pi3\bigr)$ and
$1+i=\sqrt2\bigl(\cos\frac\pi4+i\sin\frac\pi4\bigr)$, so the product is
$$
2\sqrt2\left(\cos\left(\frac\pi3+\frac\pi4\right)+i\sin\left(\frac\pi3+\frac\pi4\right)\right)
=2\sqrt2\left(\cos\frac{7\pi}{12}+i\sin\frac{7\pi}{12}\right).
$$
Comparing real and imaginary parts with the direct answer, then
rationalizing,
$$
\cos\frac{7\pi}{12}=\frac{1-\sqrt3}{2\sqrt2}=\boxed{\frac{\sqrt2-\sqrt6}4},
\qquad
\sin\frac{7\pi}{12}=\frac{1+\sqrt3}{2\sqrt2}=\boxed{\frac{\sqrt2+\sqrt6}4}.
$$
Check: $(1-\sqrt3)^2+(1+\sqrt3)^2=(4-2\sqrt3)+(4+2\sqrt3)=8=\bigl(2\sqrt2\bigr)^2$,
and $7\pi/12=105^\circ$ is in quadrant II, where cosine is negative
($\approx-0.2588$) and sine is positive ($\approx0.9659$).

**Exercise 25.** Rotate the point $(2,-1)$ about the origin through
$\pi/4$ counterclockwise. Then, separately, rotate $(2,-1)$ a quarter
turn clockwise.

**Solution.** Counterclockwise through $\pi/4$: multiply $2-i$ by
$\cos\frac\pi4+i\sin\frac\pi4=\frac{\sqrt2}2(1+i)$:
$$
(2-i)\cdot\frac{\sqrt2}2(1+i)=\frac{\sqrt2}2\left(2+2i-i-i^2\right)
=\frac{\sqrt2}2(3+i)=\frac{3\sqrt2}2+\frac{\sqrt2}2i,
$$
so the image is $\boxed{\left(\frac{3\sqrt2}2,\ \frac{\sqrt2}2\right)}$.

Quarter turn clockwise: multiply by $-i$ (Exercise 9):
$$
-i(2-i)=-2i+i^2=-1-2i,
$$
so the image is $\boxed{(-1,-2)}$, in agreement with $(a,b)\mapsto(b,-a)$.
Check: both images have modulus $\sqrt5$, the same as $2-i$.

**Exercise 26.** Find the complex number $w$ such that multiplication
by $w$ rotates every point clockwise through $\pi/6$ about $0$ and
doubles its distance from $0$. Write $w$ in the form $a+bi$.

**Solution.** The modulus is $|w|=2$, and clockwise through $\pi/6$ means the
argument is $-\pi/6$:
$$
w=2\left(\cos\left(-\frac\pi6\right)+i\sin\left(-\frac\pi6\right)\right)
=2\left(\frac{\sqrt3}2-\frac12i\right)=\boxed{\sqrt3-i}.
$$
Check: $|\sqrt3-i|=\sqrt{3+1}=2$, and $\cos\theta=\sqrt3/2$,
$\sin\theta=-1/2$ gives $\theta=-\pi/6$.

**Exercise 27.** Use polar form to explain why $z\,\overline z$ is
always a nonnegative real number. Compare with Exercise 22.

**Solution.** Let $z=r(\cos\theta+i\sin\theta)$. By Exercise 22,
$\overline z=r\bigl(\cos(-\theta)+i\sin(-\theta)\bigr)$. Multiplying
moduli and adding angles,
$$
z\,\overline z=r\cdot r\bigl(\cos(\theta-\theta)+i\sin(\theta-\theta)\bigr)
=r^2(\cos0+i\sin0)=r^2=|z|^2\ge0.
$$
The conjugate has the same length and the opposite angle, so the rotation
by $\theta$ is undone by the rotation by $-\theta$, and only the scaling
$r\cdot r$ remains. This agrees with $z\overline z=a^2+b^2$.

## Section 8: Powers and De Moivre's Formula

**Exercise 28.** Use De Moivre's formula to compute $(1-i)^8$ and
$(\sqrt3+i)^6$.

**Solution.** Write $1-i=\sqrt2\bigl(\cos(-\frac\pi4)+i\sin(-\frac\pi4)\bigr)$. Then
$$
(1-i)^8=(\sqrt2)^8\left(\cos(-2\pi)+i\sin(-2\pi)\right)=16(1+0i)=\boxed{16}.
$$
Write $\sqrt3+i=2\bigl(\cos\frac\pi6+i\sin\frac\pi6\bigr)$. Then
$$
(\sqrt3+i)^6=2^6(\cos\pi+i\sin\pi)=64(-1+0i)=\boxed{-64}.
$$
Check: $(1-i)^2=-2i$, so $(1-i)^8=(-2i)^4=16i^4=16$.

**Exercise 29.** Compute $(-1+i)^5$ in the form $a+bi$, first with
De Moivre's formula and then by using $(-1+i)^2=-2i$.

**Solution.** *De Moivre.* $-1+i=\sqrt2\bigl(\cos\frac{3\pi}4+i\sin\frac{3\pi}4\bigr)$, so
$$
(-1+i)^5=(\sqrt2)^5\left(\cos\frac{15\pi}4+i\sin\frac{15\pi}4\right).
$$
Since $\frac{15\pi}4-4\pi=-\frac\pi4$, the angle is equivalent to
$-\pi/4$, with $\cos=\frac{\sqrt2}2$ and $\sin=-\frac{\sqrt2}2$. Also
$(\sqrt2)^5=4\sqrt2$, so
$$
(-1+i)^5=4\sqrt2\left(\frac{\sqrt2}2-\frac{\sqrt2}2i\right)=\boxed{4-4i}.
$$
*Direct.* $(-1+i)^2=1-2i+i^2=-2i$ (as given), so
$(-1+i)^4=(-2i)^2=-4$ and
$$
(-1+i)^5=-4(-1+i)=4-4i.
$$
The two methods agree.

**Exercise 30.** Use $n=4$ in De Moivre's formula and
$(x+y)^4=x^4+4x^3y+6x^2y^2+4xy^3+y^4$ to express $\cos4\theta$ and
$\sin4\theta$ in terms of $\cos\theta$ and $\sin\theta$. Check your
formula for $\cos4\theta$ at $\theta=\pi/4$.

**Solution.** Let $c=\cos\theta$ and $s=\sin\theta$. With $x=c$ and $y=is$,
and $i^2=-1$, $i^3=-i$, $i^4=1$:
$$
(c+is)^4=c^4+4ic^3s-6c^2s^2-4ics^3+s^4
=(c^4-6c^2s^2+s^4)+i(4c^3s-4cs^3).
$$
By De Moivre's formula this equals $\cos4\theta+i\sin4\theta$, so
comparing real and imaginary parts,
$$
\boxed{\cos4\theta=\cos^4\theta-6\cos^2\theta\sin^2\theta+\sin^4\theta},
\qquad
\boxed{\sin4\theta=4\cos^3\theta\sin\theta-4\cos\theta\sin^3\theta}.
$$
Check at $\theta=\pi/4$: $c^2=s^2=\frac12$, so $c^4=s^4=\frac14$ and
$c^2s^2=\frac14$, giving
$$
\cos\pi=\frac14-\frac64+\frac14=-1,
$$
which is correct. For sine, $4c^3s-4cs^3=4cs(c^2-s^2)=0=\sin\pi$.

**Exercise 31.** Use the triple-angle formula to show that
$x=\cos(\pi/9)$ is a solution of $8x^3-6x-1=0$.

**Solution.** The triple-angle formula $\cos3\theta=4\cos^3\theta-3\cos\theta$
with $\theta=\pi/9$ gives
$$
4x^3-3x=\cos\frac{3\pi}9=\cos\frac\pi3=\frac12 .
$$
Multiplying by $2$, $8x^3-6x=1$, that is, $8x^3-6x-1=0$. $\square$

## Section 9: Roots and Roots of Unity

**Exercise 32.** Solve $z^4=16$ using polar form, and compare with
Exercise 18. Then list the six sixth roots of unity in the form
$a+bi$.

**Solution.** Since $16=16(\cos0+i\sin0)$ and $\sqrt[4]{16}=2$,
$$
z=2\left(\cos\frac{2k\pi}4+i\sin\frac{2k\pi}4\right)
=2\left(\cos\frac{k\pi}2+i\sin\frac{k\pi}2\right),\qquad k=0,1,2,3,
$$
giving $\boxed{z=2,\ 2i,\ -2,\ -2i}$. This is the same list as in
Exercise 18. For the sixth roots of unity,
$z_k=\cos\frac{k\pi}3+i\sin\frac{k\pi}3$ for $k=0,\dots,5$:
$$
\boxed{1,\quad \frac12+\frac{\sqrt3}2i,\quad -\frac12+\frac{\sqrt3}2i,\quad -1,\quad
-\frac12-\frac{\sqrt3}2i,\quad \frac12-\frac{\sqrt3}2i}.
$$
Check: the roots with $k=0,2,4$ are the cube roots of unity,
$1$ and $-\frac12\pm\frac{\sqrt3}2i$, as in Exercise 16.

**Exercise 33.** Find the three solutions of $z^3=8i$ in the form
$a+bi$, and plot them. Check one solution by cubing it.

**Solution.** Since $8i=8\bigl(\cos\frac\pi2+i\sin\frac\pi2\bigr)$ and
$\sqrt[3]8=2$,
$$
z_k=2\left(\cos\frac{\pi/2+2k\pi}3+i\sin\frac{\pi/2+2k\pi}3\right),\qquad k=0,1,2.
$$
The angles are $\frac\pi6$, $\frac{5\pi}6$, and $\frac{3\pi}2$:
$$
z_0=2\left(\frac{\sqrt3}2+\frac12i\right)=\sqrt3+i,\qquad
z_1=2\left(-\frac{\sqrt3}2+\frac12i\right)=-\sqrt3+i,\qquad
z_2=2(0-i)=-2i.
$$
$$
\boxed{z=\sqrt3+i,\quad -\sqrt3+i,\quad -2i}
$$

![The three solutions square root of 3 plus i, minus square root of 3 plus i, and minus 2i of z cubed equals 8i, at equal scale on both axes, on the dotted circle of radius 2 and forming an equilateral triangle](figures/HW9-fig-ex33-cube-roots-8i.svg){width=346px}

Check $z_0$: $(\sqrt3+i)^2=3+2\sqrt3\,i+i^2=2+2\sqrt3\,i$, and
$$
(\sqrt3+i)^3=(2+2\sqrt3\,i)(\sqrt3+i)=2\sqrt3+2i+6i+2\sqrt3\,i^2=8i.
$$

**Exercise 34.** Find both square roots of $1+\sqrt3\,i$ in the form
$a+bi$. Check one by squaring it.

**Solution.** Since $1+\sqrt3\,i=2\bigl(\cos\frac\pi3+i\sin\frac\pi3\bigr)$,
$$
z=\sqrt2\left(\cos\left(\frac\pi6+k\pi\right)+i\sin\left(\frac\pi6+k\pi\right)\right),\qquad k=0,1.
$$
For $k=0$: $\sqrt2\left(\frac{\sqrt3}2+\frac12i\right)=\frac{\sqrt6}2+\frac{\sqrt2}2i$.
For $k=1$ the angle increases by $\pi$, which negates the number:
$$
\boxed{z=\pm\left(\frac{\sqrt6}2+\frac{\sqrt2}2\,i\right)}.
$$
Check: $\left(\frac{\sqrt6}2+\frac{\sqrt2}2i\right)^2=\frac64-\frac24
+2\cdot\frac{\sqrt6\sqrt2}4\,i=1+\frac{\sqrt{12}}2\,i=1+\sqrt3\,i$.

**Exercise 35.** Let $\omega=\cos\frac{2\pi}3+i\sin\frac{2\pi}3$.
Show that $1+\omega+\omega^2=0$ in two ways: by computing with the
$a+bi$ forms, and by factoring $\omega^3-1$. What does this say about
the centroid (Lecture 1) of the triangle with vertices $1$, $\omega$,
and $\omega^2$?

**Solution.** *With the $a+bi$ forms.* $\omega=-\frac12+\frac{\sqrt3}2i$, and by
De Moivre $\omega^2=\cos\frac{4\pi}3+i\sin\frac{4\pi}3=-\frac12-\frac{\sqrt3}2i$. Then
$$
1+\omega+\omega^2=\left(1-\frac12-\frac12\right)+\left(\frac{\sqrt3}2-\frac{\sqrt3}2\right)i=0.
$$
*By factoring.* By De Moivre, $\omega^3=\cos2\pi+i\sin2\pi=1$, so
$$
0=\omega^3-1=(\omega-1)(\omega^2+\omega+1).
$$
Since $\omega\ne1$, the factor $\omega-1\ne0$, and the zero-product property gives
$\omega^2+\omega+1=0$.

The centroid of the triangle with vertices $1$, $\omega$, $\omega^2$ is the
average of the vertices (Lecture 1):
$$
\frac{1+\omega+\omega^2}3=0 .
$$
So the centroid is the origin, which is also the center of the unit circle
through the three vertices. The cube roots of unity form an equilateral
triangle centered at $0$.
