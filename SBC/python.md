
# Matemática e Geometria

## 1. Verificar se um número é primo (Miller-Rabin)

Implementação determinística para números menores que 2^64.

```python
def is_prime(n):
    if n < 2:
        return False

    small_primes = [2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37]

    for p in small_primes:
        if n % p == 0:
            return n == p

    d = n - 1
    s = 0

    while d % 2 == 0:
        d //= 2
        s += 1

    for a in [2, 325, 9375, 28178, 450775, 9780504, 1795265022]:
        if a % n == 0:
            continue

        x = pow(a, d, n)

        if x == 1 or x == n - 1:
            continue

        for _ in range(s - 1):
            x = pow(x, 2, n)

            if x == n - 1:
                break
        else:
            return False

    return True
```

## 2. Listar primos até N (Crivo de Eratóstenes)

Encontra todos os números primos até um limite N.

```python
def sieve(n):
    is_prime = [True] * (n + 1)
    is_prime[0] = False

    if n >= 1:
        is_prime[1] = False

    for i in range(2, int(n**0.5) + 1):
        if is_prime[i]:
            for j in range(i * i, n + 1, i):
                is_prime[j] = False

    return [i for i in range(n + 1) if is_prime[i]]
```

## 3. Distância de um ponto a um segmento de reta

Calcula a menor distância entre um ponto P e um segmento AB.

```python
def dist_point_segment(px, py, ax, ay, bx, by):
    dx = bx - ax
    dy = by - ay

    if dx == 0 and dy == 0:
        return ((px - ax)**2 + (py - ay)**2)**0.5

    t = ((px - ax) * dx + (py - ay) * dy) / (dx**2 + dy**2)
    t = max(0, min(1, t))

    closest_x = ax + t * dx
    closest_y = ay + t * dy

    return ((px - closest_x)**2 + (py - closest_y)**2)**0.5
```
