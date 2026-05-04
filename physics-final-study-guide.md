# Physics Final — Study Guide

Cumulative study guide for an introductory college E&M course.
Covers electrostatics through quantum mechanics. Self-contained:
every formula and convention you need is on this page.

---

## Constants

- $\epsilon_0 = 8.854\times 10^{-12}$ C²/N·m² (permittivity of free space)
- $k = \dfrac{1}{4\pi\epsilon_0} \approx 8.99\times 10^{9}$ N·m²/C² (Coulomb constant)
- $\mu_0 = 4\pi\times 10^{-7}$ T·m/A (permeability of free space)
- $c = 1/\sqrt{\mu_0\epsilon_0} \approx 3.00\times 10^{8}$ m/s
- $e = 1.602\times 10^{-19}$ C (elementary charge)
- $m_e = 9.109\times 10^{-31}$ kg, $m_p = 1.673\times 10^{-27}$ kg
- $h = 6.626\times 10^{-34}$ J·s, $\hbar = h/(2\pi) = 1.055\times 10^{-34}$ J·s
- $hc = 1240$ eV·nm (useful for photon problems)
- 1 eV = $1.602\times 10^{-19}$ J

---

## 1. Coulomb's Law and Electric Fields

**Force between two point charges:**
$$F = k\frac{q_1 q_2}{r^2},\quad \vec F = k\frac{q_1 q_2}{r^2}\hat r$$
Like signs repel, opposite signs attract. Forces from multiple
charges superpose vector-wise.

**Field of a point charge:** $\vec E = kq\hat r/r^2$. Field points
*away from* positive charges and *toward* negative.

**Force on a charge in a field:** $\vec F = q\vec E$.

**Continuous distributions:**
$$\vec E = k\int\frac{dq}{r^2}\hat r$$
where $dq = \lambda\, d\ell$ (line), $\sigma\, dA$ (surface), or
$\rho\, dV$ (volume). **Always use symmetry to identify which
components cancel before integrating.**

**Standard results to memorize:**
- Infinite line of charge: $E = \dfrac{\lambda}{2\pi\epsilon_0 r}$ (radial)
- Infinite plane of charge: $E = \dfrac{\sigma}{2\epsilon_0}$ (perpendicular, both sides)
- Ring of charge $Q$, radius $R$, on axis at $z$: $E_z = \dfrac{kQz}{(z^2+R^2)^{3/2}}$
- Arc of charge subtending half-angle $\theta_0$, radius $R$, linear density $\lambda$:
  $E = \dfrac{\lambda\sin\theta_0}{2\pi\epsilon_0 R}$ (toward/away from arc)

**Electric dipole** (charges $\pm q$ separated by $\vec d$):
- Dipole moment $\vec p = q\vec d$ (points from $-$ to $+$)
- Torque in field: $\vec\tau = \vec p\times\vec E$
- Energy in field: $U = -\vec p\cdot\vec E$ (lowest when $\vec p$ aligns with $\vec E$)

---

## 2. Gauss's Law

$$\oint\vec E\cdot d\vec A = \frac{Q_\text{enc}}{\epsilon_0}$$

Use it when the symmetry makes $E$ either constant on the Gaussian
surface or perpendicular to it (so the dot product is zero or
$E\cdot A$). Three canonical surfaces:

| Symmetry | Gaussian surface |
|---|---|
| Spherical (point, sphere, shell) | concentric sphere |
| Cylindrical (line, wire, infinite cylinder) | coaxial cylinder |
| Planar (sheet, slab) | pillbox straddling the plane |

**Conductor in equilibrium:** $\vec E = 0$ inside. All excess
charge sits on the outer surface. Field just outside conductor
surface: $E = \sigma/\epsilon_0$ (perpendicular).

**Spherical shell of charge $Q$, radius $R$:**
- Outside ($r > R$): $E = kQ/r^2$ (acts like a point charge)
- Inside ($r < R$): $E = 0$

**Two parallel sheets** with surface densities $\pm\sigma$ a
distance $d$ apart: field is $\sigma/\epsilon_0$ between them,
zero outside. (Each sheet contributes $\sigma/(2\epsilon_0)$;
they superpose.)

---

## 3. Electric Potential

**Definitions:**
- $V_b - V_a = -\int_a^b\vec E\cdot d\vec\ell$
- $\vec E = -\nabla V$
- For a point charge: $V = kq/r$ (zero at infinity)
- Potential energy of two charges: $U = kq_1 q_2/r$

**Equipotential surfaces** are perpendicular to field lines. The
surface of a conductor is an equipotential; the interior is at the
same potential as the surface.

**Spherical shell of charge $Q$, radius $R$:**
- $V_\text{outside}(r) = kQ/r$
- $V_\text{inside}(r) = kQ/R$ (constant equal to surface value)
- Center: $V = kQ/R$, $E = 0$

**Work done by external agent** to move charge $q$ from $a$ to $b$:
$W_\text{ext} = q(V_b - V_a)$.

---

## 4. Capacitance and Dielectrics

**Definition:** $C = Q/V$. Units: farads (F) = C/V.

**Parallel plate** (area $A$, gap $d$): $C = \epsilon_0 A/d$.

**With dielectric** of constant $\kappa$ filling the gap:
$C \to \kappa C$. Field inside dielectric: $E = E_0/\kappa$.

**Slab of thickness $b$ inserted into gap $d$** (slab is
conductor or fully-filling dielectric): the slab becomes an
equipotential and only the remaining gap $(d-b)$ holds field, so
$C = \dfrac{\epsilon_0 A}{d-b}$.

**Combinations:**
- Series: $\dfrac{1}{C_\text{eq}} = \sum\dfrac{1}{C_i}$ — same Q on each
- Parallel: $C_\text{eq} = \sum C_i$ — same V across each

**Energy stored:**
$$U = \tfrac12 CV^2 = \tfrac12\frac{Q^2}{C} = \tfrac12 QV$$

**Energy density** of E-field: $u = \tfrac12\epsilon_0 E^2$.

**Inserting a dielectric** with the battery disconnected (Q
fixed): U *decreases* (slab gets pulled in by the field). With the
battery connected (V fixed): U *increases* (battery does work).

---

## 5. Current, Resistance, Ohm's Law

- $I = dQ/dt$, units amperes (A) = C/s
- Current density: $\vec J = nq\vec v_d$ where $n$ is carrier number density
- Ohm's law: $V = IR$
- Resistance of a wire: $R = \rho L/A$ ($\rho$ = resistivity)
- Power dissipated: $P = IV = I^2 R = V^2/R$

---

## 6. DC Circuits and Kirchhoff's Laws

**Junction rule:** $\sum I_\text{in} = \sum I_\text{out}$ at every
node. (Charge conservation.)

**Loop rule:** $\sum\Delta V = 0$ around any closed loop. (Energy
conservation.) Walk the loop; battery $-$ to $+$ is $+\mathcal E$;
crossing a resistor in the direction of assumed current is $-IR$.

**Series resistors:** $R_\text{eq} = \sum R_i$.
**Parallel resistors:** $\dfrac{1}{R_\text{eq}} = \sum\dfrac{1}{R_i}$.

**Node-voltage method** (fastest for problems with ≤2 unknown
nodes): pick one node as ground, write KCL at every other node in
terms of node voltages, solve linear system.

---

## 7. RC Circuits

Time constant: $\tau = RC$.

**Charging** (battery $\mathcal E$, initially uncharged):
$$Q(t) = C\mathcal E\bigl(1 - e^{-t/\tau}\bigr),\quad I(t) = \frac{\mathcal E}{R}e^{-t/\tau}$$

**Discharging** (initial charge $Q_0$):
$$Q(t) = Q_0 e^{-t/\tau},\quad I(t) = \frac{Q_0}{RC}e^{-t/\tau}$$

**Limits:** at $t = 0$ a capacitor acts like a wire (no voltage
across it yet); at $t = \infty$ it acts like an open circuit (no
current flowing through it).

---

## 8. Magnetic Force on Charges and Wires

**Lorentz force** on a moving charge:
$$\vec F = q\vec v\times\vec B,\quad |F| = qvB\sin\theta$$
Direction by right-hand rule (point fingers along $\vec v$, curl
toward $\vec B$, thumb gives $\vec F$ for positive $q$; flip for
negative).

**Charged particle in uniform B perpendicular to v:** circular motion.
- Radius: $r = mv/(qB)$
- Period: $T = 2\pi m/(qB)$ (independent of speed!)
- Cyclotron frequency: $\omega = qB/m$

**Velocity selector** (crossed E and B): only $v = E/B$ passes through.

**Mass spectrometer:** after acceleration through potential V, particle
enters B-field perpendicular; $m = qB^2 r^2/(2V)$.

**Force on a current-carrying wire:**
$$\vec F = I\vec L\times\vec B,\quad |F| = ILB\sin\theta$$

**Force per unit length between two parallel wires** distance $d$ apart,
carrying $I_1$ and $I_2$: $F/L = \mu_0 I_1 I_2/(2\pi d)$. Same direction
→ attract; opposite → repel.

**Sliding bar problem** (constant current $I$, length $L$, in field
$B$, mass $M$, no friction): $a = ILB/M$, so $v(t) = (ILB/M)t$.

---

## 9. Magnetic Torque, Hall Effect

**Hall voltage** (current $I$ in slab thickness $t$, field B perpendicular):
$$V_H = \frac{IB}{nqt}$$
Sign of $V_H$ tells you the sign of the charge carriers.

**Magnetic moment of a current loop:** $\vec\mu = NI\vec A$
($\vec A$ normal direction by right-hand rule along current).

**Torque on a current loop in B-field:** $\vec\tau = \vec\mu\times\vec B$.

**Energy:** $U = -\vec\mu\cdot\vec B$ (minimized when $\vec\mu \parallel \vec B$).

---

## 10. Sources of B: Biot–Savart and Ampère

**Biot–Savart law:**
$$d\vec B = \frac{\mu_0}{4\pi}\frac{I\, d\vec\ell\times\hat r}{r^2}$$

**Standard results to memorize:**
| Source | Field |
|---|---|
| Long straight wire, distance $r$ | $B = \dfrac{\mu_0 I}{2\pi r}$ (azimuthal, RHR) |
| Circular loop $R$, on axis at $z$ | $B = \dfrac{\mu_0 I R^2}{2(R^2+z^2)^{3/2}}$ |
| Center of loop ($z = 0$) | $B = \dfrac{\mu_0 I}{2R}$ |
| Solenoid, $n$ turns/length, inside | $B = \mu_0 n I$ (uniform) |
| Toroid, $N$ total turns, radius $r$ | $B = \dfrac{\mu_0 NI}{2\pi r}$ |
| Infinite sheet of current, density $\sigma$ A/m | $B = \mu_0\sigma/2$ on each side, opposite directions |

**Ampère's law:**
$$\oint\vec B\cdot d\vec\ell = \mu_0 I_\text{enc}$$
Use it for high-symmetry problems (long wires, solenoids,
toroids, infinite sheets/slabs of current). Pick an Amperian
loop along which $\vec B$ is constant in magnitude and parallel
(or perpendicular) to $d\vec\ell$.

**Outside a uniform cylindrical current distribution:** treat the
current as if concentrated along the axis.

**Inside a uniform cylindrical current** (radius $R$, total current $I$,
at radius $r < R$): $B = \mu_0 I r/(2\pi R^2)$.

---

## 11. Faraday's Law and Lenz's Law

**Magnetic flux:** $\Phi_B = \int\vec B\cdot d\vec A$. Units: weber (Wb).

**Faraday's law:**
$$\mathcal E = -\frac{d\Phi_B}{dt}$$
For an N-turn coil: multiply by N.

**Lenz's law:** the induced current flows in the direction whose
own magnetic field *opposes the change* in flux. Always sanity-check
your Faraday answer with Lenz.

**How flux changes:** B changes, area changes, or orientation changes.
$\Phi_B = BA\cos\theta$ for uniform B through flat area.

**Motional EMF** (conducting rod length $L$ moving at velocity $v$
perpendicular to B in a circuit): $\mathcal E = BLv$.

**Rotating coil generator** (N turns, area $A$, angular velocity $\omega$):
$\mathcal E(t) = NBA\omega\sin(\omega t)$.

**Eddy currents** are induced loops of current in solid conductors
moving through B-fields; they dissipate energy and oppose the motion.

---

## 12. Inductors and Magnetic Energy

**Self-inductance:** $\mathcal E = -L\dfrac{dI}{dt}$. Units: henries (H) = V·s/A.

**Solenoid inductance:** $L = \mu_0 n^2 V$ ($n$ = turns per length, $V$ = volume).

**Energy stored in inductor:** $U = \tfrac12 LI^2$.

**Energy density of B-field:** $u = \dfrac{B^2}{2\mu_0}$.

**LR circuit** (battery $\mathcal E$, inductor $L$, resistor $R$):
$$I(t) = \frac{\mathcal E}{R}\bigl(1 - e^{-t/\tau}\bigr),\quad \tau = L/R$$
Decay (after disconnecting battery): $I(t) = I_0 e^{-t/\tau}$.

**Limits:** at $t = 0$ an inductor acts like an open circuit (resists
change in current); at $t = \infty$ it acts like a wire.

**LC oscillator** (no resistance): energy sloshes between capacitor
and inductor with angular frequency
$$\omega_0 = \frac{1}{\sqrt{LC}}$$
$Q(t) = Q_0\cos(\omega_0 t)$, $I(t) = -\omega_0 Q_0\sin(\omega_0 t)$.

---

## 13. AC Circuits and Resonance

**Reactances:**
- Capacitive: $X_C = 1/(\omega C)$
- Inductive: $X_L = \omega L$

**Series LCR circuit driven at angular frequency $\omega$:**
- Impedance: $Z = \sqrt{R^2 + (X_L - X_C)^2}$
- Peak current: $I_0 = V_0/Z$
- Phase angle: $\tan\phi = (X_L - X_C)/R$ (current lags voltage when $X_L > X_C$)

**Resonance** at $\omega_0 = 1/\sqrt{LC}$: $X_L = X_C$, $Z = R$,
maximum current.

**Average power dissipated:**
$$P_\text{avg} = I_\text{rms}^2 R = V_\text{rms}I_\text{rms}\cos\phi$$
where $\cos\phi = R/Z$ is the power factor and
$I_\text{rms} = I_0/\sqrt{2}$.

**Transformer** (ideal): $\dfrac{V_2}{V_1} = \dfrac{N_2}{N_1}$,
$\dfrac{I_2}{I_1} = \dfrac{N_1}{N_2}$.

---

## 14. Maxwell's Equations and Displacement Current

The four equations in integral form:

$$\oint\vec E\cdot d\vec A = \frac{Q_\text{enc}}{\epsilon_0}$$
$$\oint\vec B\cdot d\vec A = 0$$
$$\oint\vec E\cdot d\vec\ell = -\frac{d\Phi_B}{dt}$$
$$\oint\vec B\cdot d\vec\ell = \mu_0\Bigl(I_\text{enc} + \epsilon_0\frac{d\Phi_E}{dt}\Bigr)$$

**Displacement current:** $I_d = \epsilon_0 \dfrac{d\Phi_E}{dt}$.
This is what closes the loop between charging capacitor plates,
where there's no actual charge flow but a changing E-field acts
like a current for Ampère's law.

---

## 15. Electromagnetic Waves

In vacuum, E and B are perpendicular to each other and to the
propagation direction. $\vec E\times\vec B$ points in the direction
of propagation.

- $c = 1/\sqrt{\mu_0\epsilon_0}$
- $E = cB$ (instantaneous values)
- For sinusoidal wave: $E = E_0\sin(kx - \omega t)$, $B = B_0\sin(kx - \omega t)$
- Wavelength × frequency: $\lambda f = c$, $\omega = ck$

**Poynting vector** (energy flux, W/m²):
$$\vec S = \frac{1}{\mu_0}\vec E\times\vec B$$

**Intensity** (time-averaged Poynting magnitude):
$$I = \frac{E_0^2}{2\mu_0 c} = \frac{c\epsilon_0 E_0^2}{2}$$

**Radiation pressure:**
- Perfect absorber: $P = I/c$
- Perfect reflector: $P = 2I/c$

---

## 16. Geometric Optics

**Reflection:** $\theta_\text{incident} = \theta_\text{reflected}$
(measured from the normal).

**Snell's law:** $n_1\sin\theta_1 = n_2\sin\theta_2$.

**Total internal reflection** when going from higher to lower index
($n_1 > n_2$): occurs when $\theta_1 > \theta_c$ where
$\sin\theta_c = n_2/n_1$.

**Index of refraction:** $n = c/v$ in the medium. Light slows down
in a denser medium but frequency is unchanged; wavelength shrinks
to $\lambda/n$.

**Mirror / lens equation:**
$$\frac{1}{s_o} + \frac{1}{s_i} = \frac{1}{f}$$
- $s_o$ = object distance (always positive for real object)
- $s_i$ = image distance (positive if image on the same side as outgoing light, negative otherwise)
- $f$ = focal length

**Sign convention summary:**
| Element | $f > 0$ | $f < 0$ |
|---|---|---|
| Mirror | concave (converging) | convex (diverging) |
| Lens | converging (biconvex) | diverging (biconcave) |

**Magnification:** $m = -s_i/s_o$. $|m| > 1$ enlarged, $m < 0$ inverted.

**Lensmaker's equation** (thin lens in air):
$$\frac{1}{f} = (n-1)\left(\frac{1}{R_1} - \frac{1}{R_2}\right)$$
$R$ positive if center of curvature is on the outgoing side.

**Real image** = light actually converges there (can be projected
on a screen). **Virtual image** = light only appears to come from
there (cannot be projected).

---

## 17. Wave Optics

**Huygens' principle:** every point on a wavefront acts as a source
of secondary spherical wavelets; the next wavefront is the
envelope.

**Young's double slit** (slit separation $d$, screen distance $L$,
wavelength $\lambda$):
- Bright fringes (maxima): $d\sin\theta = m\lambda$, $m = 0, \pm1, \pm2,\dots$
- Dark fringes (minima): $d\sin\theta = (m+\tfrac12)\lambda$
- Fringe spacing on screen (small angle): $\Delta y = \lambda L/d$

**Single slit diffraction** (slit width $a$):
- Dark fringes: $a\sin\theta = m\lambda$, $m = \pm1, \pm2,\dots$ (note: $m\ne 0$)
- Central bright maximum is twice as wide as the others

**Diffraction grating:** $d\sin\theta = m\lambda$, but the maxima
are very sharp and bright.

**Thin film interference:** light reflecting off two surfaces of a
film thickness $t$, index $n_\text{film}$. Optical path difference is $2nt$.
Add a $\lambda/2$ phase shift for each reflection where light goes
from lower-n to higher-n medium. Constructive vs destructive depends
on the parity of those shifts:

| Boundaries | Constructive | Destructive |
|---|---|---|
| Both reflections shift (e.g. air-film-glass with n_film < n_glass) | $2nt = m\lambda$ | $2nt = (m+\tfrac12)\lambda$ |
| Only one reflection shifts (e.g. soap film in air) | $2nt = (m+\tfrac12)\lambda$ | $2nt = m\lambda$ |

**Polarization:**
- Unpolarized light through a polarizer → intensity drops to $I_0/2$.
- Polarized light through a polarizer at angle $\theta$ to its axis (Malus's law): $I = I_0\cos^2\theta$.
- Brewster's angle (reflected light is fully polarized): $\tan\theta_B = n_2/n_1$.

---

## 18. Special Relativity — Kinematics

**Two postulates:**
1. The laws of physics are the same in all inertial frames.
2. The speed of light in vacuum is $c$ in every inertial frame.

**Lorentz factor:** $\gamma = \dfrac{1}{\sqrt{1 - v^2/c^2}}$. Always $\gamma\ge 1$.

**Time dilation:** a clock moving at speed $v$ relative to you
ticks slower:
$$\Delta t = \gamma\,\Delta t_0$$
$\Delta t_0$ = proper time = time between two events that occur at
the *same place* in some frame. Proper time is always the *shortest*.

**Length contraction:** an object moving at speed $v$ relative to
you is shorter along the direction of motion:
$$L = L_0/\gamma$$
$L_0$ = proper length = length measured in the object's rest
frame. Proper length is always the *longest*.

**Lorentz transformations** (frame S' moves at velocity $v$ along
the +x axis relative to S):
$$x' = \gamma(x - vt),\quad t' = \gamma(t - vx/c^2)$$
$$x = \gamma(x' + vt'),\quad t = \gamma(t' + vx'/c^2)$$

**Velocity addition** (object moves at $u$ in S; what's its velocity
$u'$ in S'?):
$$u' = \frac{u - v}{1 - uv/c^2}$$
$$u = \frac{u' + v}{1 + u'v/c^2}$$
For $v, u \ll c$ this reduces to the Galilean $u' = u - v$. Light
($u = c$) gives $u' = c$ as required.

**Simultaneity is relative.** Events simultaneous in one frame are
generally not simultaneous in another.

---

## 19. Special Relativity — Dynamics

**Relativistic momentum:** $p = \gamma mv$.

**Total energy:** $E = \gamma mc^2$.

**Rest energy:** $E_0 = mc^2$.

**Kinetic energy:** $K = E - E_0 = (\gamma - 1)mc^2$.

**Energy-momentum relation:**
$$E^2 = (pc)^2 + (mc^2)^2$$

**Massless particles** (photons): $m = 0$, so $E = pc$.

**Useful limits:**
- $v \ll c$: $K \approx \tfrac12 mv^2$ (Newtonian)
- $v \to c$: $E \to \infty$, $\gamma \to \infty$ — can't reach $c$ with mass

---

## 20. Old Quantum Theory

**Blackbody radiation:**
- Wien's displacement law: $\lambda_\text{max} T = 2.898\times 10^{-3}$ m·K
- Stefan-Boltzmann: total radiated power per unit area $= \sigma T^4$, $\sigma = 5.67\times 10^{-8}$ W/m²K⁴

**Photon energy and momentum:**
$$E = h\nu = \frac{hc}{\lambda},\quad p = \frac{h}{\lambda} = \frac{E}{c}$$

**Photoelectric effect:** light incident on metal ejects electrons
if photon energy exceeds the work function $\phi$:
$$K_\text{max} = h\nu - \phi$$
- Threshold frequency: $\nu_0 = \phi/h$ (below this no electrons)
- Stopping potential: $eV_s = K_\text{max}$
- $K_\text{max}$ depends on frequency, not intensity. Intensity affects
  the *number* of electrons.

**Compton scattering** (photon scatters off free electron, wavelength
shifts by):
$$\Delta\lambda = \lambda' - \lambda = \frac{h}{m_e c}(1 - \cos\theta)$$
$h/(m_e c) = 2.43\times 10^{-12}$ m is the Compton wavelength.

**de Broglie wavelength** (any massive particle has wave nature):
$$\lambda = \frac{h}{p}$$
For non-relativistic $K$: $p = \sqrt{2mK}$.

**Bohr model of hydrogen:**
- Allowed radii: $r_n = n^2 a_0$, $a_0 = 0.529\times 10^{-10}$ m (Bohr radius)
- Allowed energies: $E_n = -13.6\text{ eV}/n^2$
- Photon emitted in transition $n_i \to n_f$: $h\nu = E_{n_i} - E_{n_f}$
- Rydberg: $\dfrac{1}{\lambda} = R\bigl(\dfrac{1}{n_f^2} - \dfrac{1}{n_i^2}\bigr)$, $R = 1.097\times 10^7$ /m

---

## 21. Quantum Mechanics

**Heisenberg uncertainty:**
$$\Delta x\,\Delta p \ge \hbar/2,\quad \Delta E\,\Delta t \ge \hbar/2$$

**Wave function $\psi(x,t)$** describes the quantum state.
$|\psi(x,t)|^2$ is the probability *density* of finding the particle
at $x$. Normalization:
$$\int_{-\infty}^{\infty}|\psi|^2\,dx = 1$$

Probability of finding particle in $[a,b]$: $\int_a^b |\psi|^2\,dx$.

**Time-independent Schrödinger equation** (1D, potential $V(x)$):
$$-\frac{\hbar^2}{2m}\frac{d^2\psi}{dx^2} + V(x)\psi = E\psi$$

**Particle in a 1D infinite square well** (length $L$, $V = 0$
inside, $V = \infty$ outside):
- Allowed wavefunctions: $\psi_n(x) = \sqrt{\dfrac{2}{L}}\sin\Bigl(\dfrac{n\pi x}{L}\Bigr)$, $n = 1,2,3,\dots$
- Allowed energies: $E_n = \dfrac{n^2\pi^2\hbar^2}{2mL^2} = \dfrac{n^2 h^2}{8mL^2}$
- Ground state energy is *not zero* (zero-point energy from uncertainty)

**Hydrogen atom** (full quantum treatment gives same energies as Bohr):
$E_n = -13.6\text{ eV}/n^2$. Quantum numbers $n, \ell, m_\ell, m_s$
specify the state. Selection rule for photon transitions:
$\Delta\ell = \pm 1$.

---

## Strategy for the Exam

1. **Re-derive any sample problems from the midterms in 30 minutes
   each from a blank page.** If you can do that, the early-material
   blocks of the final are locked.

2. **For each new topic block (optics, relativity, quantum), do
   3–5 textbook problems** at standard end-of-section level. Focus on:
   - Snell's law + lens equation arithmetic
   - Double-slit fringe spacing and one thin-film parity problem
   - One time-dilation, one length-contraction, one Lorentz
     velocity addition
   - One photoelectric, one de Broglie wavelength, one
     hydrogen-transition photon
   - One particle-in-a-box energy

3. **Build a one-page formula sheet** organized exactly like the
   sections above. The act of writing it out commits the equations
   to memory even if you can't bring it in.

4. **Drill RHR and Lenz's-law direction calls until automatic.**
   Easy free points.

5. **Symmetry first, integrate second.** On every E or B field
   problem, ask "what cancels?" before reaching for an integral.

6. **Check units and limits.** Does your formula reduce to the
   Newtonian / Galilean / electrostatic answer in the appropriate
   limit? Are units right? Both catches save points.

Most likely time-pressure failure modes:
- AC LCR phase angle / power factor — practice one full problem
- Thin-film parity (when does a $\lambda/2$ phase shift occur on each surface)
- Lorentz velocity addition sign (which frame is moving in which direction)
- Hydrogen photon emission vs absorption (sign of $\Delta E$)
