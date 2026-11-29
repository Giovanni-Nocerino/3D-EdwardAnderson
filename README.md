# 3D Edwards–Anderson Spin Glass

Monte Carlo simulation of the three-dimensional **Edwards–Anderson (EA) spin-glass model** with Gaussian couplings, written in plain Python/NumPy.

The notebook samples the model's equilibrium behaviour across temperatures, studies the overlap distribution $P(q)$, and compares single-spin-flip **Metropolis** with **Parallel Tempering** (replica exchange).

## The model

Ising spins $S_i = \pm 1$ sit on an $L \times L \times L$ cubic lattice with periodic boundary conditions and interact with their nearest neighbours:

$$
H = -\sum_{\langle i,j \rangle} J_{ij}\, S_i S_j, \qquad J_{ij} \sim \mathcal{N}(0, 1).
$$

The random couplings make the system **frustrated**: no configuration satisfies every bond, and at low temperature the spins freeze into irregular, sample-dependent patterns. Magnetization is not an order parameter here, so the analysis relies on the **overlap** between configurations:

$$
q = \frac{1}{N} \sum_{k=1}^{N} S_k^{(a)} S_k^{(b)}.
$$

## What the notebook covers

1. **Model implementation**: couplings, local field, energy, and the single-flip energy change $\Delta E = 2 S_i h_i$.
2. **Metropolis and Parallel Tempering** kernels.
3. **Magnetization**: why it fails as an order parameter for the EA model, compared with the Ising ferromagnet ($J_{ij} = +1$).
4. **Equilibration diagnostics**: running averages and the integrated autocorrelation time, used to choose the thermalization length and sampling interval.
5. **Overlap distribution $P(q)$**:
   - with Metropolis, which stays trapped in one free-energy valley at low $T$;
   - with Parallel Tempering, which restores the $q \to -q$ symmetry;
   - at fixed $T$ for several lattice sizes $L = 2, \dots, 5$.
6. **Disorder averages** over 20 coupling realisations: $\overline{P(q)}$ and the second moment $\overline{\langle q^2 \rangle}$.
7. **Binder cumulant** $U = 1 - \overline{\langle q^4 \rangle} / \big(3\, \overline{\langle q^2 \rangle}^2\big)$, with jackknife errors.

## Results

**Parallel Tempering gives a symmetric $P(q)$** for a single disorder sample ($L=3$). The peaks at $q = \pm 1$ sharpen as the temperature decreases:

![Overlap distribution from Parallel Tempering](figures/pq_parallel_tempering.png)

**The disorder-averaged $P(q)$** goes from a Gaussian centred at $q = 0$ (paramagnetic regime, $T = 3$) to two symmetric peaks at $q \approx \pm 0.9$ (frozen regime, $T = 0.5$). At low temperature, individual samples (grey) differ strongly from each other:

![Disorder-averaged overlap distribution](figures/pq_disorder_average.png)

**The Binder cumulant** decreases monotonically from $U \approx 0.63$ at $T = 0.3$, close to the two-peak limit $2/3$, to $U \approx 0.09$ at $T = 3$, approaching the Gaussian limit $0$:

![Disorder-averaged Binder cumulant](figures/binder_cumulant.png)

### Limitations

Most of the analysis uses $L = 3$ (27 spins), so the results describe a **finite-size crossover**, not a phase transition. Locating the spin-glass transition (estimated at $T_c \approx 0.95$ in the literature for the Gaussian 3D EA model) requires the crossing of the Binder cumulant curves $U_L(T)$ for several, larger lattice sizes. That needs a compiled or vectorised implementation and many more disorder samples, and is the natural extension of this project.

The overlap is computed between time-separated snapshots of the same Markov chain, following the original Edwards–Anderson definition. With ergodic dynamics (Parallel Tempering) and well-decorrelated snapshots, this estimates the same distribution as the more common two-replica overlap.

## Running the notebook

Requirements: Python ≥ 3.10 with `numpy`, `scipy`, `matplotlib` and Jupyter.

```bash
pip install numpy scipy matplotlib jupyter
jupyter notebook edwards_anderson_3d.ipynb
```

All random number generators are seeded, so results are reproducible. The Monte Carlo loops are pure Python: a full run takes about **30 minutes** on a recent laptop, mostly spent in the disorder average and in the lattice-size comparison.

## Repository structure

```
edwards_anderson_3d.ipynb  # the full analysis (code, plots, discussion)
figures/                   # figures used in this README, exported from the notebook
LICENSE                    # MIT license
```

## License

Released under the [MIT License](LICENSE).

## References

- S. F. Edwards and P. W. Anderson, *Theory of spin glasses*, J. Phys. F: Met. Phys. **5**, 965 (1975).
- K. Hukushima and K. Nemoto, *Exchange Monte Carlo method and application to spin glass simulations*, J. Phys. Soc. Jpn. **65**, 1604 (1996).
- H. G. Katzgraber, M. Körner and A. P. Young, *Universality in three-dimensional Ising spin glasses: A Monte Carlo study*, Phys. Rev. B **73**, 224432 (2006).
