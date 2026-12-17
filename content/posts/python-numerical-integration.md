---
title: "파이썬으로 구현하는 수치 적분"
date: 2026-12-10T10:00:00+09:00
categories: ["프로그래밍"]
tags: ["python", "수치해석"]
draft: false
---

정적분을 해석적으로 구할 수 없을 때는 구간을 잘게 나누어 근사한다. 이 글에서는 사다리꼴 공식과 심프슨 공식을 파이썬으로 구현하고 오차를 비교한다.

## 구현

사다리꼴 공식은 각 소구간을 직선으로, 심프슨 공식은 이차 곡선으로 근사한다. 심프슨 공식은 구간 수 $n$ 이 짝수여야 한다.

```python
import math
from typing import Callable


def trapezoid(f: Callable[[float], float], a: float, b: float, n: int) -> float:
    """사다리꼴 공식으로 [a, b] 구간의 정적분을 근사한다."""
    h = (b - a) / n
    total = 0.5 * (f(a) + f(b))
    for i in range(1, n):
        total += f(a + i * h)
    return total * h


def simpson(f: Callable[[float], float], a: float, b: float, n: int) -> float:
    """심프슨 1/3 공식으로 [a, b] 구간의 정적분을 근사한다. n은 짝수다."""
    if n % 2:
        raise ValueError("n must be even")
    h = (b - a) / n
    total = f(a) + f(b)
    for i in range(1, n):
        total += (4 if i % 2 else 2) * f(a + i * h)
    return total * h / 3


if __name__ == "__main__":
    exact = 2.0  # sin(x)를 0부터 pi까지 적분한 값
    for n in (4, 8, 16, 32):
        t = trapezoid(math.sin, 0, math.pi, n)
        s = simpson(math.sin, 0, math.pi, n)
        print(f"n={n:>2}  trapezoid err={abs(t - exact):.2e}  simpson err={abs(s - exact):.2e}")
```

## 결과

실행하면 다음과 같은 출력을 얻는다.

```text
n= 4  trapezoid err=1.04e-01  simpson err=4.56e-03
n= 8  trapezoid err=2.58e-02  simpson err=2.69e-04
n=16  trapezoid err=6.43e-03  simpson err=1.66e-05
n=32  trapezoid err=1.61e-03  simpson err=1.03e-06
```

$n$ 을 두 배로 늘릴 때 사다리꼴 공식의 오차는 약 $1/4$, 심프슨 공식의 오차는 약 $1/16$ 로 줄어든다. 각각 $O(h^2)$, $O(h^4)$ 수렴 차수와 일치한다.
