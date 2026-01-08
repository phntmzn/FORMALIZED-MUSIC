Below is a **formal synthesis of the text (Chapter II → transition to Chapter III of Xenakis’ *Formalized Music*)**, followed by **explicit Python realizations** of the core constructions: grains, screens, entropy (ataxy), and Markovian linking of screens.

---

## Context and works referenced



Author and works explicitly cited:

- **[Iannis Xenakis](chatgpt://generic-entity?number=0)**
- **[Diamorphoses](chatgpt://generic-entity?number=1)**
- **[Concret PH](chatgpt://generic-entity?number=2)**
- **[Philips Pavilion](chatgpt://generic-entity?number=3)**
- **[UNESCO](chatgpt://generic-entity?number=4)**

---

## Core theoretical consolidation

### 1. Granular hypothesis (temporary lemma)

All sound is treated as an **integration of grains** (sonic quanta), each defined by:

- frequency F  
- intensity G  
- duration Δt (often ignored after discretization)

A complex sound is therefore a **cloud of grains**, statistically distributed in a four-dimensional space:

```
(Frequency × Intensity × Density × Time)
```

This is not a metaphor: it is the foundational abstraction that allows **macroscopic control** over sound without microscopic determinism.

---

### 2. Screens

A **screen** is a discretized slice of the audible plane (F, G) at time Δt:

- the plane is tiled into cells ΔF × ΔG
- each cell may contain 0…k grains
- the distribution of grains follows stochastic laws

A sound’s life is a **book of screens** ordered lexicographically in time.

This replaces waveform-level description with **statistical topology**.

---

### 3. Density and stochastic placement

Grains within cells are not fixed:

- real sounds fluctuate around equilibrium
- **topographic fixity** (classic electronic music) is a pathological special case
- realistic sound requires **statistical mobility**

Density is governed by:

- Poisson law for sparse grains
- Gaussian law for high densities

---

### 4. Ataxy (entropy as musical parameter)

Order / disorder is quantified via **entropy**, borrowing from:

- Boltzmann
- Shannon
- communication theory

For a probability distribution \( p_i \):

\[
H = -\sum p_i \log_2 p_i
\]

Applied independently to:

- time (inter-onset intervals)
- frequency (melodic spread)
- intensity (dynamic spread)
- density

A **pure sine wave** has entropy 0.  
**White noise** approaches infinite entropy.

Music is defined as **controlled fluctuation of entropy**, not entropy itself.

---

### 5. Screens classified by entropy pairs

Each screen is classified by entropy of:

- frequency distribution
- intensity distribution

Examples:

- (0,0): single pure sound
- (n,0): ordered pitch, varied dynamics
- (∞,∞): stochastic noise field

Operations on screens mirror **set theory**:

- union
- intersection
- complement
- difference

---

### 6. Linking screens: stochastic mechanisms

Successive screens form a **protocol**:

```
A B A A C B B A ...
```

Transitions are modeled as:

- deterministic mappings
- or stochastic transformations
- or **Markov chains**

This elevates composition to the level of **mechanism design**.

A fugue is a deterministic machine.  
Stochastic music is a probabilistic machine.

---

### 7. Final compositional reduction

To make synthesis feasible, Xenakis reduces screen analysis to **three criteria**:

1. Topography (where grains occur)
2. Density (how many grains)
3. Pure ataxy (entropy of transitions)

Chapter III proceeds by formalizing **criterion 3** using Markovian matrices.

---

## Python realizations

Below are **direct computational equivalents** of Xenakis’ constructs.

---

## 1. Grain and screen representation

```python
import numpy as np

class Grain:
    def __init__(self, freq, amp):
        self.freq = freq
        self.amp = amp

class Screen:
    def __init__(self, f_bins, g_bins):
        self.f_bins = f_bins
        self.g_bins = g_bins
        self.grid = [[[] for _ in g_bins] for _ in f_bins]

    def add_grain(self, grain):
        f_idx = np.digitize(grain.freq, self.f_bins) - 1
        g_idx = np.digitize(grain.amp, self.g_bins) - 1
        if 0 <= f_idx < len(self.f_bins) and 0 <= g_idx < len(self.g_bins):
            self.grid[f_idx][g_idx].append(grain)
```

---

## 2. Poisson-distributed density (screen construction)

```python
def poisson_screen(f_bins, g_bins, mean_density):
    screen = Screen(f_bins, g_bins)

    for f in range(len(f_bins)):
        for g in range(len(g_bins)):
            k = np.random.poisson(mean_density)
            for _ in range(k):
                freq = np.random.uniform(f_bins[f], f_bins[min(f+1, len(f_bins)-1)])
                amp = np.random.uniform(g_bins[g], g_bins[min(g+1, len(g_bins)-1)])
                screen.add_grain(Grain(freq, amp))
    return screen
```

---

## 3. Entropy (ataxy) of a screen

```python
def entropy_from_counts(counts):
    total = sum(counts)
    if total == 0:
        return 0.0
    probs = [c / total for c in counts if c > 0]
    return -sum(p * np.log2(p) for p in probs)

def screen_entropy(screen):
    freq_counts = [sum(len(cell) for cell in col) for col in screen.grid]
    amp_counts = []
    for g in range(len(screen.g_bins)):
        amp_counts.append(sum(len(screen.grid[f][g]) for f in range(len(screen.f_bins))))
    return {
        "frequency_entropy": entropy_from_counts(freq_counts),
        "amplitude_entropy": entropy_from_counts(amp_counts)
    }
```

---

## 4. Markovian linking of screens

```python
def estimate_transition_matrix(sequence):
    states = sorted(set(sequence))
    index = {s: i for i, s in enumerate(states)}
    matrix = np.zeros((len(states), len(states)))

    for a, b in zip(sequence[:-1], sequence[1:]):
        matrix[index[a], index[b]] += 1

    row_sums = matrix.sum(axis=1, keepdims=True)
    matrix = np.divide(matrix, row_sums, where=row_sums != 0)
    return states, matrix
```

---

## 5. Example protocol

```python
protocol = ["A","B","A","A","C","B","B","A","C","C","A"]
states, P = estimate_transition_matrix(protocol)

print(states)
print(P)
```

This matrix is the **mechanism** governing the sonic evolution.

---

## Final synthesis

This chapter establishes that:

- sound is **statistical matter**
- composition is **mechanism design**
- timbre is **cloud topology**
- form is **entropy modulation**
- determinism is a limiting case of probability

Xenakis does not add mathematics to music.  
He **redefines music as a mathematical field of forces**, perceived at macroscopic scale.

Chapter III proceeds by formalizing **pure ataxy** as a compositional control dimension.

If you want, the next step can be:

- full Markov screen composer
- entropy-controlled form generator
- MIDI or audio synthesis from screens
- direct mapping to granular synthesis engines