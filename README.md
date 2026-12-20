# Poseidon's Kiss

An exploratory 2D fluid simulation of how toilet bowl geometry affects splash height. The study compares 54 bowl profiles across 888 runs. In archived validation, the selected custom profile reduced median peak splash height by **4.6%** and reduced the number of high splashes from **17 to 8** out of 120 matched trials per profile.

[![Video preview showing the seated mannequin and a bowl cross-section during impact](media/preview.jpg)](https://raw.githubusercontent.com/noclipepe/poseidons-kiss/main/media/poseidons-kiss.mp4)

[Watch the original MP4](https://raw.githubusercontent.com/noclipepe/poseidons-kiss/main/media/poseidons-kiss.mp4)

## Methodology

- **Geometry.** Each bowl is a 2D cross-section defined by left and right distances from the centerline at seven elevations. All profiles start with a water depth of 100 mm, so the amount of water varies with geometry.
- **Solver.** A hybrid FLIP/PIC model advances the fluid on a 6 mm grid for 340 steps of 1.5 ms each. The bottom of a circular impactor starts 230 mm above the nominal waterline. The impactor follows a prescribed trajectory.
- **Screening.** Six idealized reference profiles and 48 generated profiles faced the same 12 conditions. Four impactor radii (18, 23, 27, and 31 mm) were crossed with three horizontal offsets (−15, 0, and +15 mm). The generated profiles comprised 24 initial candidates and two rounds of 12 variants derived from the three current leaders. Profiles were ranked by median peak splash height across 648 runs.
- **Validation.** The highest-ranked reference and generated profiles faced 120 new matched conditions, for 240 additional runs. The search used random seed 1791 and sampled radii and offsets uniformly from 16 to 32 mm and −20 to +20 mm, respectively.

The primary metric is the peak fluid-marker height above the initial waterline. A trial counts as a **high splash** if at least three fluid markers simultaneously reach or exceed 97 mm above that waterline anywhere in the cross-section.

## Archived results

| Metric | Wide basin (profile 4) | Custom #18 (profile 23) |
| --- | ---: | ---: |
| Screening median peak height | 79.7 mm | 63.7 mm |
| Validation median peak height | 78.67 mm | 75.05 mm |
| Validation high splashes | 17 / 120 | 8 / 120 |

The video's **53%** figure is the rounded relative reduction in high-splash counts.

The archive includes the [888 trial records](data/runs.csv), [54 profiles](data/profiles.csv), and [NumPy arrays](data/study.npz). Profile indices in the data are zero-based. The [original study notes](Study.txt) document the experimental setup and the video replay.

## Reproducibility

### Verify the archived data

From the repository root, use Python 3 with NumPy installed.

```sh
python3 -m pip install numpy
python3 verify.py
```

The verifier compares the CSV results with the NumPy arrays, checks each profile's offsets and radii against the screening grid or the seeded validation inputs in `search.py`, and prints the validation summary.

### Run a fresh search

On Linux with GNU C++ and the same Python dependencies, run these commands from the repository root.

```sh
g++ -std=c++17 -O3 -ffast-math solve.cpp -o solve
python3 search.py
python3 verify.py .
```

The search writes new `runs.csv`, `profiles.csv`, and `study.npz` files in the repository root. Running `verify.py .` reads those generated files. Running `verify.py` without an argument reads the original files under `data/`.

The seed is fixed. Compiler and floating-point differences can still change particle trajectories, rankings, and which profiles advance. A later run documented in the archive used GCC 14.2.0 and NumPy 2.3.5 and selected Classic oval (profile 0) and Custom #18 (profile 23), with 17 and 7 high splashes, respectively. The table and video report the original Wide basin comparison.

## Limitations

The model is two-dimensional and omits air, surface tension, out-of-plane flow, and flushing. It uses approximate incompressibility and prescribed impactor motion without fluid feedback on the impactor. No physical validation or convergence study was performed. The high-splash threshold measures marker height and provides no estimate of body contact. The results describe the tested profiles and conditions. The 3D scenes in the video illustrate the experiment.

By [@noclipepe](https://x.com/noclipepe)
