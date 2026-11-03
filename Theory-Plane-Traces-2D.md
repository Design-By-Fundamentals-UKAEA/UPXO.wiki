# Theory: Plane Traces in 2D Sections

## Summary

- A planar feature (a twin lamella face, a martensite packet boundary) intersects a 2D section along a line, the trace.
- The trace direction depends on the plane normal in the sample frame. The measured width of a lamella in the section is larger than its true thickness unless the plane is perpendicular to the section.
- A known crystal orientation gives four candidate traces for {111} planes. An observed trace identifies the plane only if one candidate is nearer than the others.

---

## 1. Setting

The section is the sample XY plane with normal $\mathbf e_z = (0,0,1)$. A plane has unit normal $\mathbf n_s$ in the sample frame. For a crystal plane with normal $\mathbf n_c$ in a grain of orientation $R$ (crystal to sample),

```math
\mathbf n_s = R\,\mathbf n_c .
```

Write $n_z = \mathbf n_s\cdot\mathbf e_z$. The angle $\alpha$ between the plane normal and the section normal satisfies $\cos\alpha = |n_z|$.

---

## 2. Trace direction

The trace lies in the section and is perpendicular to the projection of $\mathbf n_s$ onto the section:

```math
\mathbf t = \mathbf e_z \times \mathbf n_s = (-n_y,\ n_x,\ 0), \qquad \phi = \mathrm{atan2}(n_x,\,-n_y)\bmod 180^\circ ,
```

where $\phi$ is the trace angle measured from the sample X axis. A plane whose normal is parallel to $\mathbf e_z$ has no defined trace (it lies in the section).

![Trace geometry](https://raw.githubusercontent.com/Design-By-Fundamentals-UKAEA/UPXO/dev/wikidocs/assets/theory/04_trace_geometry.png)

---

## 3. Apparent width

Two parallel planes a distance $t_0$ apart bound a lamella. The section cuts them in two parallel lines. The in-plane projection of the unit normal has length $\sqrt{1-n_z^2} = \sin\alpha$. The distance between the lines, measured in the section perpendicular to the trace, is

```math
w = \frac{t_0}{\sin\alpha} = \frac{t_0}{\sqrt{1-n_z^2}} .
```

- $\alpha = 90^\circ$ (plane perpendicular to the section): $w = t_0$.
- $\alpha \to 0^\circ$ (plane nearly parallel to the section): $w \to \infty$.

For infinite parallel-sided slabs whose normals are uniformly distributed over the sphere, the density of $\alpha$ on $[0,\pi/2]$ is $\sin\alpha$, and

```math
\langle w\rangle = t_0\int_0^{\pi/2}\frac{1}{\sin\alpha}\,\sin\alpha\,d\alpha = \frac{\pi}{2}\,t_0 \approx 1.571\,t_0 .
```

The mean apparent width of randomly oriented lamellae overestimates the true thickness by about 57%. A textured material or a selection of the planes closest to perpendicular gives a smaller factor.

---

## 4. Identifying the plane from an observed trace

For a grain of known orientation $R$ the four {111} planes give four predicted trace angles $\phi_k$. The plane assigned to an observed trace angle $\phi_{\mathrm{obs}}$ is the one minimising

```math
\delta_k = \min\!\left(|\phi_{\mathrm{obs}}-\phi_k|,\ 180^\circ-|\phi_{\mathrm{obs}}-\phi_k|\right).
```

The assignment is ambiguous when two predicted traces are within the measurement tolerance of one another. A single section cannot give the inclination of the plane below the surface; the trace fixes only the direction of the line in the section.

---

## 5. In UPXO

- **2D twin generation.** The {111} plane used for a lamella is the one with the largest norm of the projection $(n_x,n_y)$. Its trace direction is perpendicular to that projection and is reported in [0°, 180°). This is the plane most nearly perpendicular to the section, so the apparent width is closest to the true thickness.
- **3D structures.** Plane normals are used directly in the sample frame; no section is involved. Sections taken from a 3D structure show the traces and apparent widths described above.
- **FM steels.** Packet planes are the same four {111} family of the parent austenite. Block and packet boundaries have the traces given by section 2.
