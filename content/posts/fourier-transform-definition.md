---
title: "푸리에 변환의 정의"
date: 2026-12-09T10:00:00+09:00
categories: ["수학"]
tags: ["푸리에 변환", "신호처리"]
draft: false
---

푸리에 변환은 시간 영역의 신호를 주파수 영역으로 옮기는 적분 변환이다. 이 글에서는 연속 시간 푸리에 변환의 정의와 기본 성질을 정리한다.

## 정의

적분 가능한 함수 $f(t)$ 에 대해 푸리에 변환 $\hat{f}(\omega)$ 는 다음과 같이 정의한다.

$$
\hat{f}(\omega) = \int_{-\infty}^{\infty} f(t)\, e^{-i \omega t} \, dt
$$

역변환은 다음과 같다.

$$
f(t) = \frac{1}{2\pi} \int_{-\infty}^{\infty} \hat{f}(\omega)\, e^{i \omega t} \, d\omega
$$

여기서 $\omega$ 는 각주파수(rad/s)이다. 주파수 $\xi$ (Hz)를 쓰면 $\omega = 2\pi \xi$ 이고, 계수 $\frac{1}{2\pi}$ 가 사라진 대칭형 정의를 얻는다.

## 기본 성질

선형성과 시간 이동 성질은 정의에서 바로 유도된다. 상수 $a, b$ 와 이동량 $t_0$ 에 대해 다음이 성립한다.

- 선형성: $\mathcal{F}\{a f + b g\} = a \hat{f} + b \hat{g}$
- 시간 이동: $\mathcal{F}\{f(t - t_0)\} = e^{-i \omega t_0} \hat{f}(\omega)$

합성곱 정리는 시간 영역의 합성곱이 주파수 영역의 곱이 된다는 성질이다.

$$
\mathcal{F}\{f * g\} = \hat{f}(\omega)\, \hat{g}(\omega),
\qquad
(f * g)(t) = \int_{-\infty}^{\infty} f(\tau)\, g(t - \tau)\, d\tau
$$

## 파스발 정리

신호의 에너지는 두 영역에서 같다.

$$
\int_{-\infty}^{\infty} |f(t)|^2 \, dt = \frac{1}{2\pi} \int_{-\infty}^{\infty} |\hat{f}(\omega)|^2 \, d\omega
$$
