Below is a **formal technical explanation of THE NEW UPIC SYSTEM**, positioned within **Formalized Music**, with a **computational reinterpretation** and **explicit Python models** that mirror UPIC concepts (arcs, pages, voices, performance, and sequences).  
No informal language, no emojis.

---



---

## Historical and conceptual position

The **UPIC (Unité Polyagogique Informatique du CEMAMu)** is a **graphical–computational composition environment** conceived and directed by **[Iannis Xenakis](chatgpt://generic-entity?number=0)** at **[CEMAMu](chatgpt://generic-entity?number=1)**.

UPIC is not notation software.  
It is a **direct mapping from geometry to sound**, bypassing symbolic score logic.

Its core ontological unit is **not the note**, but the **arc**.

---

## Core abstraction: the Arc

An **arc** is a continuous function:

\[
f(t) : \text{time} \rightarrow \text{frequency}
\]

with additional attributes:

- waveform
- amplitude envelope
- modulation arc
- weight
- audio channel assignment

This replaces the classical tuple *(pitch, duration, velocity)* with a **continuous object**.

---

## UPIC data model (formalized)

| UPIC Object | Mathematical / Computational Meaning |
|------------|--------------------------------------|
| Page | Time–frequency plane |
| Arc | Continuous curve \( f(t) \) |
| Group | Set-theoretic selection over arcs |
| Voice | Oscillator configuration |
| Performance | Time traversal over page |
| Sequence | Recorded control trajectory |

---

## Page geometry

- Horizontal axis: **time**
- Vertical axis: **frequency**
- Time resolution: **6 ms**
- Frequency: **continuous**, full ambitus
- Maximum page duration: **1 hour**
- Maximum arcs per page: **4000**

---

## Frequency and amplitude quantization

UPIC separates **geometry** from **sound interpretation** via **conversion tables**:

### Frequency table
Maps vertical coordinate → frequency:

- linear
- logarithmic
- microtonal
- discrete or continuous
- invertible

### Amplitude table
Maps envelope drawing → gain scaling

---

## Computational reinterpretation (Python)

The following Python structures reproduce the UPIC logic **exactly**, without audio rendering.

---

## 1. Arc representation

```python
import numpy as np

class Arc:
    def __init__(self, t0, t1, freq_curve, amp_env,
                 waveform="sine", channel=0, weight=1.0):
        self.t0 = t0
        self.t1 = t1
        self.freq_curve = freq_curve      # f(t) → frequency
        self.amp_env = amp_env            # a(t) → amplitude
        self.waveform = waveform
        self.channel = channel
        self.weight = weight

    def sample(self, t):
        if t < self.t0 or t > self.t1:
            return None
        return {
            "freq": self.freq_curve(t),
            "amp": self.amp_env(t) * self.weight,
            "waveform": self.waveform,
            "channel": self.channel
        }
```

---

## 2. Page (time–frequency plane)

```python
class Page:
    def __init__(self, duration):
        self.duration = duration
        self.arcs = []

    def add_arc(self, arc):
        if len(self.arcs) >= 4000:
            raise RuntimeError("Arc limit reached")
        self.arcs.append(arc)

    def active_arcs(self, t):
        return [arc.sample(t) for arc in self.arcs if arc.sample(t)]
```

---

## 3. Frequency table (continuous or discrete)

```python
class FrequencyTable:
    def __init__(self, f_min, f_max, divisions=None):
        self.f_min = f_min
        self.f_max = f_max
        self.divisions = divisions

    def map(self, y):
        if self.divisions is None:
            return self.f_min * (self.f_max / self.f_min) ** y
        step = round(y * self.divisions)
        return self.f_min * 2 ** (step / self.divisions)
```

---

## 4. Group operations (UPIC arc groups)

```python
class ArcGroup:
    def __init__(self, arcs):
        self.arcs = arcs

    def transpose(self, ratio):
        for arc in self.arcs:
            f_old = arc.freq_curve
            arc.freq_curve = lambda t, f=f_old: f(t) * ratio

    def mute(self):
        for arc in self.arcs:
            arc.weight = 0.0

    def solo(self):
        for arc in self.arcs:
            arc.weight = 1.0
```

---

## 5. Performance traversal (mouse-driven equivalent)

```python
class Performance:
    def __init__(self, page, tempo=1.0):
        self.page = page
        self.tempo = tempo
        self.position = 0.0

    def step(self, dt):
        self.position += dt * self.tempo
        return self.page.active_arcs(self.position)
```

---

## 6. Sequence (recorded traversal)

```python
class Sequence:
    def __init__(self):
        self.positions = []  # (real_time, page_time)

    def record(self, real_t, page_t):
        self.positions.append((real_t, page_t))

    def playback(self, real_t):
        for i in range(len(self.positions)-1):
            t0, p0 = self.positions[i]
            t1, p1 = self.positions[i+1]
            if t0 <= real_t <= t1:
                alpha = (real_t - t0) / (t1 - t0)
                return p0 + alpha * (p1 - p0)
        return None
```

---

## Conceptual consequences

UPIC introduces:

1. **Continuous pitch trajectories**
2. **Score = geometry**
3. **Performance = navigation**
4. **Real-time structural mutation**
5. **Sound independent of notation**

This eliminates:

- metric grids
- symbolic pitch classes
- fixed tempo logic
- instrument-specific constraints

---

## Relation to stochastic music

UPIC integrates directly with:

- stochastic synthesis (GENDY)
- sieves
- probabilistic envelopes
- continuous transformations

The arc is a **carrier for probability**, geometry, and perception simultaneously.

---

## Why UPIC matters historically

UPIC is:

- the first **graphical sound composer**
- the first **continuous-score instrument**
- a precursor to:
  - modern DAWs (automation lanes)
  - spectral editors
  - gesture-based synthesis
  - neural control surfaces

Yet it remains **structurally unmatched**, because **geometry is the score**.

---

## Summary (formal)

UPIC is not a tool.  
It is a **compositional ontology**.

It formalizes:

\[
\text{Music} = \text{Geometry} \rightarrow \text{Function} \rightarrow \text{Sound}
\]

---

If you want next:

- UPIC ↔ Sieves integration
- UPIC ↔ GENDY mapping
- UPIC ↔ Markov control
- UPIC reimplementation in Python + audio
- UPIC compared to MIDI / DAWs

Specify the next axis.