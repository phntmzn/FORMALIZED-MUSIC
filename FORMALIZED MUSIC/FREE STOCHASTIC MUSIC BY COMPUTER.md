Below is a **structured synthesis of “Free Stochastic Music by Computer” (Achorripsis → ST/10-1)** together with **direct Python realizations** of each computational idea Xenakis describes: minimum constraints, stochastic sequencing, density memory, orchestral composition, event timing, pitch memory, glissando speed, duration laws, and inverse-CDF sampling.  

Python examples are included throughout. No emojis are used.

---

## Context



- **[Iannis Xenakis](chatgpt://generic-entity?number=0)**
- **[Achorripsis](chatgpt://generic-entity?number=1)**
- **[ST/10-1, 080262](chatgpt://generic-entity?number=2)**

---

## 1. The paradox resolved

Xenakis’ argument is not that **computers create music**, but that:

- Music already consists of **mental machines** (constraints + choices).
- Some of these machines are **mathematizable**.
- Computers merely **accelerate and externalize** them.
- Creativity shifts from note-writing to **scheme invention and exploration**.

This leads to the principle of **minimum constraints**:
> impose only what is necessary for perceptual coherence, leave the rest stochastic.

Achorripsis is the canonical example.

---

## 2. Global structure (minimum constraints)

A work consists of independent **sequences** \( a_j \):

- Durations \( a_j \): stochastic, fixed mean
- Density \( (DA)_j \): stochastic, with weak memory
- Everything else conditioned only by these two parameters

No themes, no motives, no form in the classical sense.

---

## 3. Sequence duration as Poisson process

Durations follow an exponential law:

\[
P(a \le x) = 1 - e^{-\lambda x}
\]

### Python (inverse CDF)

```python
import numpy as np

def sample_duration(mean):
    y = np.random.rand()
    return -mean * np.log(1 - y)

# example
durations = [sample_duration(mean=10.0) for _ in range(10)]
```

---

## 4. Density as logarithmic stochastic variable with memory

Density range:

\[
(DA) \in [V_3 e^0, V_3 e^R]
\]

Memory law:

\[
(DA)_j = V_3 e^x
\quad \text{with} \quad
p(x)\,dx = \frac{3}{s}\left(1 - \frac{x}{s}\right)dx
\]

### Python

```python
def density_with_memory(prev_u, R, V3):
    # triangular distribution biased toward continuity
    x = np.random.triangular(0, prev_u, R)
    return V3 * np.exp(x), x

V3 = 0.11
R = 10
da, u = density_with_memory(prev_u=5, R=R, V3=V3)
```

---

## 5. Orchestral composition as function of density

Timbres are grouped into **classes**.
Class probabilities interpolate linearly between density layers.

\[
q_T = (n-x)(e_{n,T}-e_{n+1,T}) + e_{n,T}
\]

### Python

```python
def interpolate_probs(x, n, e_n, e_n1):
    return (n - x) * (e_n - e_n1) + e_n

# example with 4 classes
e_n  = np.array([0.4, 0.3, 0.2, 0.1])
e_n1 = np.array([0.2, 0.3, 0.3, 0.2])
q = interpolate_probs(x=0.6, n=1, e_n=e_n, e_n1=e_n1)
q /= q.sum()
```

---

## 6. Event count and attack times

Number of events:

\[
N_a = \lfloor a_j \cdot (DA)_j \rfloor + 1
\]

Attack intervals:

\[
\Delta t = -\frac{\ln y}{(DA)_j}
\]

### Python

```python
def event_times(duration, density):
    t = 0.0
    times = []
    while t < duration:
        dt = -np.log(np.random.rand()) / density
        t += dt
        times.append(t)
    return times

times = event_times(duration=8.0, density=12.0)
```

---

## 7. Instrument selection (urn model)

1. Choose class \( r \) by \( q_T \)
2. Choose instrument within class by \( p_n \)

### Python

```python
def choose_instrument(class_probs, inst_probs):
    cls = np.random.choice(len(class_probs), p=class_probs)
    inst = np.random.choice(len(inst_probs[cls]), p=inst_probs[cls])
    return cls, inst
```

---

## 8. Pitch with memory (Markov-like)

Pitch update:

\[
H_j = H_{j-1} \pm z
\quad
p(z) = \frac{3}{s}\left(1 - \frac{z}{s}\right)
\]

### Python

```python
def pitch_with_memory(prev, low, high):
    s = high - low
    z = np.random.triangular(0, 0, s)
    sign = -1 if np.random.rand() < 0.5 else 1
    h = prev + sign * z
    return np.clip(h, low, high)

pitch = pitch_with_memory(prev=60, low=40, high=85)
```

---

## 9. Glissando speed (Gaussian law)

\[
f(v) = \frac{2}{a\sqrt{\pi}} e^{-v^2/a^2}
\]

Parameter \( a \) depends on density.

### Python

```python
def gliss_speed(density):
    a = 17.7 + 35 * np.random.rand()
    v = abs(np.random.normal(0, a / np.sqrt(2)))
    return np.clip(v, 0, 75)

speed = gliss_speed(density=20)
```

---

## 10. Duration of sounds (log-Gaussian)

Constraints:
- respiration limit \( G \)
- rarity of instrument
- density

Gaussian with clipped logarithmic scaling.

### Python

```python
def sound_duration(G, rarity, density):
    zmax = G / (rarity * density + 1e-6)
    mu = np.log(zmax) / 2
    sigma = mu / 2
    x = np.random.normal(mu, sigma)
    return max(0.01, np.exp(x))

dur = sound_duration(G=4.0, rarity=0.1, density=10)
```

---

## 11. Intensity forms (urn of 44 envelopes)

Dynamic envelopes are pre-enumerated.

### Python

```python
intensity_forms = [(a,b,c) for a in range(4)
                            for b in range(4)
                            for c in range(4)]
form = intensity_forms[np.random.randint(len(intensity_forms))]
```

---

## 12. Why computers are essential here

Without machines:

- Parameter coupling is unmanageable
- Memory laws are impractical
- Exploration is too slow
- Human bias dominates

With computers:

- Constraints are **objective**
- Variants are **cheap**
- Style emerges from **statistics**
- Form becomes **explorable space**

---

## Final synthesis

“Free stochastic music” establishes:

- Composition as **probabilistic architecture**
- Sound as **mass phenomena**
- The composer as **system designer**
- The computer as **accelerator, not creator**

ST/10-1 is not a curiosity.  
It is the first fully realized **machine-executed musical form** governed by:

- minimum constraints
- controlled memory
- stochastic independence
- objective computation

This is where **algorithmic composition truly begins**.

If you want next:
- a full Python re-implementation of ST/10-1
- MIDI or audio synthesis from these structures
- mapping to modern DAWs
- comparison with contemporary generative models