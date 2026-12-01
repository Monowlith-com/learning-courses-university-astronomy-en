---
document_id: university_astronomy_en:study-path
series_id: university_astronomy_en:_index
series_part: 95
document_version: "1.0.4"
created: '2026-11-27'
updated: "2026-12-01"
title: Study path – Astronomy
author: Stephan Kühn
document_type: Study path
project_name: Learning Courses
course: astronomy
language: en
group: Study path
study_level: Bachelor
study_role: Orientation
categories:
- Education/Learning Courses
- University/Astronomy
keywords:
- Astronomy
website: https://monowlith.com
github: https://github.com/monowlith-com/learning-courses-university-astronomy-en
license: CC BY-NC-SA 4.0 International
---

# Study path – Astronomy {#studienweg}

## Preparation {#S1}

Review trigonometric functions, logarithmic scales, derivatives, integrals, Newtonian mechanics and uncertainty propagation. Use SI units; record assumptions and units for every calculation.

### Entry competencies: diagnostic self-test

Attempt the following six tasks without consulting the answers. Check not just the result but also units and reasoning. This diagnostic samples entry skills; deeper physics knowledge (mechanics, electrodynamics, thermodynamics, quantum mechanics), calculus, linear algebra, statistics and programming are assumed for the Master's portion. They are not all taught comprehensively in this astronomy course.

1. **Mechanics:** A satellite moves in a circular orbit around a mass $M$. How does its speed $v=\sqrt{GM/r}$ change at four times the radius? Derive the relation from centripetal acceleration. Review [M1-L3](30-M01-L03.md).
2. **Calculus:** Solve $dy/dt=-2y$ with $y(0)=3$ (time in seconds, coefficient in s$^{-1}$). Review [M14-L1](30-M14-L01.md).
3. **Linear algebra:** Determine the eigenvalues of the symmetric matrix with rows (2, 1) and (1, 2). Why is an eigenvector only determined up to scaling? Review matrix calculations and eigenvalue problems before [M14](30-M14-L01.md).
4. **Electrodynamics and quantum physics:** What is the energy in eV of a photon with wavelength 500 nm? Use $E=hc/\lambda$, $h=6.62607015\times10^{-34}$ J s, $c=299792458$ m/s and $1\,\mathrm{eV}=1.602176634\times10^{-19}$ J. Review [M2-L2](30-M02-L02.md), [M12-L1](30-M12-L01.md). Study Maxwell's equations and quantum states further in a foundational physics course.
5. **Statistics:** Two independent measurements have standard uncertainties of 3 and 4 in the same unit. What is the standard uncertainty of their sum? Review [M3-L3](30-M03-L03.md), [M14-L4](30-M14-L04.md).
6. **Numerical methods and programming:** Implement two Euler steps for $dy/dt=-2y$, $y(0)=3$, $\Delta t=0.1$ s. Compare the result at 0.2 s with the exact solution from task 2. Review [M14-L1](30-M14-L01.md). Record inputs, calculations and output in a reproducible file.

**Answers:** 1. $GM/r^2=v^2/r$, so $v$ halves. 2. $y=3e^{-2t}$. 3. Eigenvalues 1 and 3; linearity implies every nonzero multiple of an eigenvector satisfies the same eigenvalue equation. 4. About 2.48 eV. 5. $\sqrt{3^2+4^2}=5$. 6. $y_1=2.4$, $y_2=1.92$; exact $3e^{-0.4}\approx2.011$, absolute error about 0.091.

**Interpretation:** Classify each task as solved independently, solved with help, or still open. Review missing foundations before the linked module, then solve a variant with changed values. Supplement missing competencies in electrodynamics, quantum mechanics and experimental physics with appropriate university foundation courses and laboratories. These topics reflect typical entry expectations (e.g. Potsdam), but this is neither a comprehensive aptitude test nor evidence of admission eligibility or academic credits.

## Suggested sequence {#S2}

- [M1 – Celestial geometry and dynamics](30-M01-L01.md) · 12–18 hours; three lessons, extended reading and self-assessment.
- [M2 – Radiation and spectra](30-M02-L01.md) · 12–18 hours; three lessons, extended reading and self-assessment.
- [M3 – Observation and data](30-M03-L01.md) · 12–18 hours; three lessons, extended reading and self-assessment.
- [M4 – Planetary systems](30-M04-L01.md) · 12–18 hours; three lessons, extended reading and self-assessment.
- [M5 – Stars](30-M05-L01.md) · 12–18 hours; three lessons, extended reading and self-assessment.
- [M6 – Interstellar medium and galaxies](30-M06-L01.md) · 12–18 hours; three lessons, extended reading and self-assessment.
- [M7 – Cosmology](30-M07-L01.md) · 12–18 hours; three lessons, extended reading and self-assessment.
- [M8 – Advanced topics and synthesis](30-M08-L01.md) · 12–18 hours; three lessons, extended reading and self-assessment.

- [M9 – Celestial mechanics and planetary dynamics](30-M09-L01.md) · Bachelor elective
- [M10 – Astrobiology and habitability](30-M10-L01.md) · Bachelor elective
- [M11 – Observational data and astroinformatics](30-M11-L01.md) · Bachelor elective
- [M12 – Radiative processes and radiative transfer](30-M12-L01.md) · Bachelor–Master bridge
- [M13 – Astrophysical fluids and plasmas](30-M13-L01.md) · Bachelor–Master bridge
- [M14 – Numerical methods and statistical inference](30-M14-L01.md) · Bachelor–Master bridge
- [M15 – Solar and stellar physics](30-M15-L01.md) · Master specialisation
- [M16 – Planetary physics and exoplanet atmospheres](30-M16-L01.md) · Master specialisation
- [M17 – Interstellar medium and star formation](30-M17-L01.md) · Master specialisation
- [M18 – Galaxy dynamics and evolution](30-M18-L01.md) · Master specialisation
- [M19 – Relativistic cosmology and structure formation](30-M19-L01.md) · Master specialisation
- [M20 – Advanced astronomical instrumentation](30-M20-L01.md) · Master specialisation
- [M21 – Compact objects and high-energy astrophysics](30-M21-L01.md) · Master specialisation
- [M22 – Reproducible research project](30-M22-L01.md) · Research project

## Self-assessment and limits {#S3}

Solve exercises before viewing solutions. Retry errors with changed values; check dimensions and limiting cases. In M8 prepare a short report covering data, assumptions, calculations, uncertainty and alternative explanations. Simulation is not supervised observation practice. Additional university modules and laboratory work are required for a complete degree.

## Curriculum references {#S4}

- [Universität Bonn – Modulhandbuch B.Sc. Physik WS 2026/27](https://www.physik-astro.uni-bonn.de/de/studium/downloads/pruefungsordnungen-und-modulhandbuecher/bsphysik2_handbuch.pdf) · S. 3–7 / pp. 3–7; astro121–123; curriculum comparison, not proof of equivalence · Last accessed: 2026-11-27
- [University of Edinburgh – Astrophysics BSc Hons 2026/27](https://www.drps.ed.ac.uk/26-27/dpt/utasphb.htm) · Years 1, 3, 4; curriculum comparison, not proof of equivalence · Last accessed: 2026-11-29
- [University of Edinburgh – Observational Astronomy](https://www.drps.ed.ac.uk/26-27/dpt/cxphys09059.htm) · PHYS09059, syllabus/outcomes; curriculum comparison, not proof of equivalence · Last accessed: 2026-11-29
- [University of Edinburgh – Stars and Planets](https://www.drps.ed.ac.uk/26-27/dpt/cxphys10111.htm) · PHYS10111, summary/outcomes; curriculum comparison, not proof of equivalence · Last accessed: 2026-11-29
- [University of Edinburgh – Galaxies and Cosmology](https://www.drps.ed.ac.uk/26-27/dpt/cxphys10112.htm) · PHYS10112, description/outcomes; curriculum comparison, not proof of equivalence · Last accessed: 2026-11-29

- [Astrophysics Network Potsdam – Information for prospective students](https://taurus.astro.physik.uni-potsdam.de/en/information-prospective-students) · Bachelor program in Physics; Master’s program in Astrophysics: prerequisite knowledge and laboratory work · Last accessed: 2026-11-29

[Course overview](20-Overview.md) · [Sources](60-Sources.md)
