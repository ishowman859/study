# Generating Functions (생성함수)

## Why encode a sequence with a power series?

> One reason is that encoding a sequence with a power series helps us keep track of which term is which in the sequence.

수열을 거듭제곱급수로 표현하면 **각 숫자가 수열의 어느 위치에 있는지** 기록할 수 있다.

수열 $(a_0,a_1,a_2,\ldots)$의 ordinary generating function (보통생성함수)은

$$
A(x)=\sum_{n=0}^{\infty}a_nx^n
=a_0+a_1x+a_2x^2+\cdots
$$

로 정의한다. 여기서는 인덱스를 $0$부터 시작한다.

- **Coefficient (계수) $a_n$**: 해당 항의 값.
- **Exponent (지수) $n$**: 해당 항의 인덱스.
- **$x$**: 항의 위치를 구분하기 위한 형식적 기호로 사용할 수 있다.

**The coefficient tells us the value; the exponent tells us the position.**

## Example: keeping track of positions

수열 $(3,1,4,1,5,\ldots)$를 예로 들면,

$$
A(x)=3+x+4x^2+x^3+5x^4+\cdots.
$$

| Index $n$ | Sequence value $a_n$ | Term in $A(x)$ |
| --- | --- | --- |
| 0 | 3 | $3x^0=3$ |
| 1 | 1 | $x$ |
| 2 | 4 | $4x^2$ |
| 3 | 1 | $x^3$ |
| 4 | 5 | $5x^4$ |

$a_1$과 $a_3$의 값은 둘 다 $1$이지만, 각각 $x$와 $x^3$의 계수로 저장되므로 위치가 구분된다.

단순히 숫자들을 더하면 순서 정보를 잃지만, 서로 다른 $x$의 거듭제곱에 붙이면 계수를 읽어서 원래 수열을 복원할 수 있다.

## Zero terms still have a position

$$
(2,0,7,0,\ldots)\quad\longleftrightarrow\quad A(x)=2+7x^2.
$$

$x$항이 보이지 않는다는 것은 그 계수가 $0$이라는 뜻이다. 따라서 $7$은 여전히 $a_2$이며, 앞쪽으로 당겨지지 않는다.

계수를 꺼내는 표기법은

$$
[x^n]A(x)=a_n
$$

이다. 예를 들어 $[x^2](2+7x^2)=7$이다.

## Is convergence required?

조합론에서는 생성함수를 **formal power series (형식적 거듭제곱급수)**로 다루는 경우가 많다. 이때는 특정한 수를 $x$에 대입하여 합을 계산하는 것이 아니라, 각 차수의 계수와 그 연산을 다룬다. 따라서 수렴을 먼저 요구하지 않는다.

반면 $x$에 실제 값을 대입하여 해석학적인 함수로 다룬다면 수렴 여부를 확인해야 한다.

## A first useful operation: multiplying by x

$$
A(x)=a_0+a_1x+a_2x^2+\cdots
$$

에 $x$를 곱하면

$$
xA(x)=a_0x+a_1x^2+a_2x^3+\cdots.
$$

대응하는 수열은

$$
(a_0,a_1,a_2,\ldots)\longrightarrow(0,a_0,a_1,a_2,\ldots).
$$

즉, $x$를 곱하면 모든 계수의 위치가 한 칸 이동한다. 수열의 위치 변화를 대수적인 연산으로 표현할 수 있다는 것이 생성함수가 유용한 이유 중 하나다.
