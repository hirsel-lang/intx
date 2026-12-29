# The quotient digit in `u256.mul_div`

The four-word path uses a reciprocal of the two leading words and subtracts
the **whole** trial product. It can accept a digit by inspecting one word.
In particular, it can omit both the second decrement of the reciprocal and
a special case for equal leading words. The argument below depends on
selecting between the two full remainders.

## One step

Write $B=2^{64}$, $F=B^4$ and let $D$ be the normalized divisor. Put
$V=tB+n=\lfloor D/B^2\rfloor$, $L=D-VB^2$, and $d=D/F$. Then
$B/2\le t<B$ and $1/2\le d<1$. The fast path requires $1-d\ge 2^{-31}$. The dividend window is
$U=zF+yF/B+w$, where $0\le w<F/B$ and $0\le U<BD$. The overflow
check establishes this last inequality for the first digit. Each accepted
remainder establishes it for the next.

The initial division gives $K=B+\text{trial}$ and $0\le r<t$ with
$Kt=B^2-1-n-r$. The reciprocal correction subtracts one from $K$ when
$r<\lfloor\text{trial}\cdot n/B\rfloor$. Call the result $C$.
The code stores only $C-B$. Define
$$q+f=(zC+y)/B,\quad q\text{ integral},\quad 0\le f<1.$$
Here $q$ is `approx` and $fB$ is `bound`. Even when $z=t$, we have
$y\le n$, so $zC+y<B^2$. For $z<t$ the same follows from $C\ge B$.

Let $A=U-qD$. The code forms $A$ and $A-D$ modulo $F$. It takes the
second when $(A-D)\bmod F < fF$, which is exactly the comparison of
its top word with `bound`. It accepts the selected residue only when its
top word is below $t$. All other cases go to exact long division.

## Why the test works

Write $A/F=fd+g$. The bounds proved below are
$$-(1-d)^2 < g < 1-d+d^2.$$
Only the lower bound is needed if $A<D$.

* If $A\ge F$, the upper bound implies $f>1-d$. Then
  $(A-D)/F < fd+(1-d)^2 < f$. The subtraction is selected and its
  result fits in four words.
* If $D\le A<F$, either subtraction gives an unwrapped value. A
  remainder at least $D$ fails the top-word test.
* If $A<D$, then $A-D>-F$. Without a subtraction, a negative $A$
  wraps to a value above $D$. With a subtraction, the selection test
  implies $1-(1-f)d+g<f$, hence $1-f<1-d$. Consequently
  $(A-D)/F>-(1-d)d-(1-d)^2=-(1-d)$, so this wrapped value also
  exceeds $D$.

Thus every accepted remainder is the actual difference in $[0,D)$.
This also rules out accepting an increment that wrapped the quotient
digit, since $U<BD$.

## Bounds

Set $H=BF-CD$. Then
$$g=\frac{zH}{BF}+\frac{y}{B}(1-d)+\frac{w}{F}.$$
The identity $KV=B^3-(r+1)B+\text{trial}\cdot n$ shows that the
decrement happens exactly when $KV\ge B^3$. In either case
$CV\ge B^3-V$, giving $H\le D-(C+1)L$.

For the upper bound write $e=1/B$. It suffices to show
$$g \le (z/B)d+(y/B)(1-d)+w/F-zL/F < d^2+1-d.$$

* If $z<t$, use $z/B\le d-e$, $y/B\le 1-e$ and $w/F<e$.
* If $z=t$ and $y<n$, use $d-z/B\ge n/B^2$. The available margin
  before adding $w/F$, multiplied by $B$, is at least
  $nd/B+(B-n+1)(1-d)$. It is smallest at $n=B-1$ since $1-d>1/B$,
  and even there exceeds one.
* If $z=t$ and $y=n$, then $w<BL$ by $U<BD$. The margin before
  adding $(w-zL)/F$, multiplied by $B^2$, is at least
  $nd+(B-n)(B-t-1)$. Again this is smallest at $n=B-1$, where it
  exceeds $B-t$. That suffices because $L<B^2$.

For the lower bound only $H<0$ needs work. When $C=K$ we know
$CV<B^3$, hence $-H<CB^2<2B^3$. Thus $-g<2/B<(1-d)^2$.
The guard near the maximum divisor provides this last inequality.
For example $D=(B-3)B^3+9B^2-1$ can otherwise produce a false
increment with inputs $((2B-5)/3)B^3+1$ and $F-1$.

When $C=K-1$, write $j=K-B$ and $a=t/B$. Now
$$0<-H/B^2<C(V+1)-B^3=(j-1)(n+1)-(r+t)B.$$
In particular $j-1>t\ge B/t$. Since $j=(B^2-1-n-r)/t-B$,
replacing $n+1$ by $B$ and $r$ by zero in $(j-1)(n+1)$ can only
increase it. The gain is
$(B-1-n)(j-1-B/t)+rB/t$. Therefore
$$-g \le a(-H/F) < 1-a-a^2-(1+a)e \le (1-a-e)^2 < (1-d)^2.$$
The penultimate inequality follows from
$a(2a-1)+(3a-1)e+e^2\ge0$. This proves the bounds even when
the reciprocal would have needed a second decrement for exact division.
