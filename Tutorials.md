
#+title: Mendelian randomization and simulations with twin data

** Recap, Mendelian randomization assumptions

*** Mendelian randomization

- Uses genetic variants as instrumental variables [cite: @richmondMendelianRandomizationConcepts2022]
- Helps understand causation, but has strong assumptions [cite: @sandersonMendelianRandomizationNature2022]
  1. G (instrument) is robustly associated with X (“relevance”);
  2. G does not share common causes (C) with Y (Outcome) (“independence” or “exchangeability”); and
  3. G affects Y exclusively through its effect on X (“exclusion restriction”).


#+ATTR_HTML: :height 150px
[[/home/luis/Desktop/2024-Boulder/graphs/conditions.png]]

** Causal inference using twin-design

**** Pleiotropy is pervasive

**** Evidence from literature
:PROPERTIES:
:BEAMER_col: 0.5
:END:

- Genetic variant influences more than one trait
- Horizontal vs Vertical pleiotropy
  - It has a central role in the genetic architecture [cite: @jordanHOPSQuantitativeScore2019]
  - Pleiotropy in over 48% of significant MR [cite: @verbanckDetectionWidespreadHorizontal2018], with large distortions on MR estimates.


**** Diagrams
:PROPERTIES:
:BEAMER_col: 0.5
:END:

[[/home/luis/Desktop/2024-Boulder/graphs/pleiotropy.png]]

#+CAPTION:(LD) and polygenicity are expected to contribute to horizontal pleiotropy
[[/home/luis/Desktop/2024-Boulder/graphs/pleiotropy2.png]]


*** Why twins?

- Access to twin data
- Triangulation of findings, confirmation of a causal relationship
- Interest in the variance components or in the background confounding elements


*** Structural equation modeling - equivalence to 2SLS

**** Spec in SEM
:PROPERTIES:
:BEAMER_col: 0.5
:END:

- SEM solutions have recovered exact estimates as 2-stage least squares, with caveats [cite: @maydeu-olivaresInstrumentalVariablesTwoStage2019]
  - less convergence in weak instruments
  - slightly worse performance in ML-SEM

**** Diagram
:PROPERTIES:
:BEAMER_col: 0.5
:END:

#+CAPTION: Instrumental Variables Regression (IVR) model that enables drawing causal inferences on the target regression mode
[[/home/luis/Desktop/2024-Boulder/graphs/maydeu.png]]

*** Model

[[/home/luis/Desktop/2024-Boulder/graphs/doc.png]]


*** Direction of Causation model   [cite: @nealeMethodologyGeneticStudies1992]

**** Model specification                                         :B_block:
:PROPERTIES:
:BEAMER_col: 0.5
:BEAMER_env: block
:END:

#+CAPTION:Path diagram representing a Bidirectional DoC for one twin. =cov(A1,A2) = ra * sqrt(ax2 * ay2); cov(C1,C2) = rc * sqrt(cx2 * cy2); cov(E1,E2) = re * sqrt(ex2 * ey2)=
[[/home/luis/Desktop/2024-Boulder/graphs/doc.png]]


**** Path diagram representing a Bidirectional DoC for one twin
:PROPERTIES:
:BEAMER_col: 0.5
:END:

- Causal paths are estimated including information from the cross-twin cross-trait correlations.
- Cross-twin covariance between additive genetic effects is 0.5 (not shown) for DZ twins, as DZs are expected to share 50% of the genetic effects.
- Standard SEM symbology is used.


*** Direction of Causation

**** Model specification
:PROPERTIES:
:BEAMER_col: 0.5
:END:


#+CAPTION:Path diagram representing a Bidirectional DoC for one twin. =cov(A1,A2) = ra * sqrt(ax2 * ay2); cov(C1,C2) = rc * sqrt(cx2 * cy2); cov(E1,E2) = re * sqrt(ex2 * ey2)=
[[/home/luis/Desktop/2024-Boulder/graphs/doc.png]]


**** Problems
:PROPERTIES:
:BEAMER_col: 0.5
:END:

#+BEAMER: \small

- Bias at the phenotypic level [cite: @gillespieDirectionCausationModeling2003]
- Bias due to lack of unmodelled E confounding [cite: @rasmussenMajorLimitationDirection2019]
- Better detection of causal paths with different variance component proportions for each phenotype [cite: @maesUsingMultimodelInference2021]


*** MR-DoC model [cite: @minicaExtendingCausalityTests2018]

#+begin_latex
\begin{center}
#+end_latex


#+CAPTION:Path diagram for one twin. =cov(A1,A2) = ra * sqrt(ax2 * ay2); cov(C1,C2) = rc * sqrt(cx2 * cy2); cov(E1,E2) = re * sqrt(ex2 * ey2)=
#+ATTR_LATEX: :height 170px
[[/home/luis/Desktop/2024-Boulder/graphs/mrdoc1.png]]

#+begin_latex
\end{center}
#+end_latex



*** MR-DoC - identified cases


| x  | aX | cX | eX | aY | cY | eY | ra | rc | re | b1 | b2 | g1 | Id |
|----|----|----|----|----|----|----|----|----|----|----|----|----|-------------|
| fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | No         |
| **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **0** | **fr** | **fr** | **fr** | **Yes**         |
| **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **0** | **fr** | **Yes**         |
| **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **0**  | **fr** | **fr**  | **fr** |  **fr** | **Yes**         |
|   fr   |   fr   |   0   |   fr   |   fr   |   0   |    fr   |   fr     | 0     | fr | fr | fr  |   fr | No          |
| **fr** | **fr** | **fr** | **fr** | **fr** | **0** |  **fr** | **fr** | **0**  | **fr** | **fr**  | **fr** |  **fr** | **Yes**         |
| fr | fr | 0  | fr | fr | fr | fr | fr | 0  | fr | fr | fr | fr | No          |


*** MR-DoC - identified cases
#+BEAMER: \tiny


| x  | aX | cX | eX | aY | cY | eY | ra | rc | re | b1 | b2 | g1 | Id |
|----|----|----|----|----|----|----|----|----|----|----|----|----|-------------|
| fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | No         |
| fr | fr | fr | fr | fr | fr | fr | fr | fr | 0  | fr | fr | fr | Yes         |
| **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **0** | **fr** | **Yes**         |
| fr | fr | fr | fr | fr | fr | fr | fr | 0  | fr | fr | fr | fr | Yes         |
| fr | fr | 0  | fr | fr | 0  | fr | fr | 0  | fr | fr | fr | fr | No          |
| fr | fr | fr | fr | fr | 0  | fr | fr | 0  | fr | fr | fr | fr | Yes         |
| fr | fr | 0  | fr | fr | fr | fr | fr | 0  | fr | fr | fr | fr | No          |


#+ATTR_LATEX: :height 150px :align center
[[/home/luis/Desktop/2024-Boulder/graphs/mrdoc1_b2.png]]


*** MR-DoC - identified cases
#+BEAMER: \tiny

| x  | aX | cX | eX | aY | cY | eY | ra | rc | re | b1 | b2 | g1 | Id |
|----|----|----|----|----|----|----|----|----|----|----|----|----|-------------|
| fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | No         |
| fr | fr | fr | fr | fr | fr | fr | fr | fr | 0  | fr | fr | fr | Yes         |
| fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | 0  | fr | Yes         |
| **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **0**  | **fr** | **fr**  | **fr** |  **fr** | **Yes**         |
| fr | fr | 0  | fr | fr | 0  | fr | fr | 0  | fr | fr | fr | fr | No          |
| fr | fr | fr | fr | fr | 0  | fr | fr | 0  | fr | fr | fr | fr | Yes         |
| fr | fr | 0  | fr | fr | fr | fr | fr | 0  | fr | fr | fr | fr | No          |


#+ATTR_LATEX: :height 150px :align center
[[/home/luis/Desktop/2024-Boulder/graphs/mrdoc1_rc.png]]



*** MR-DoC - identified cases
#+BEAMER: \tiny


| x  | aX | cX | eX | aY | cY | eY | ra | rc | re | b1 | b2 | g1 | Id |
|----|----|----|----|----|----|----|----|----|----|----|----|----|-------------|
| fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | No         |
| fr | fr | fr | fr | fr | fr | fr | fr | fr | 0  | fr | fr | fr | Yes         |
| fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | 0  | fr | Yes         |
| fr | fr | fr | fr | fr | fr | fr | fr | 0  | fr | fr | fr | fr | Yes         |
| fr | fr | 0  | fr | fr | 0  | fr | fr | 0  | fr | fr | fr | fr | No          |
| **fr** | **fr** | **fr** | **fr** | **fr** | **0** |  **fr** | **fr** | **0** | **fr** | **fr** | **fr** |  **fr** | **Yes**         |
| fr | fr | 0  | fr | fr | fr | fr | fr | 0  | fr | fr | fr | fr | No          |


#+ATTR_LATEX: :height 150px :align center
[[/home/luis/Desktop/2024-Boulder/graphs/mrdoc1_noC.png]]



*** MR-DoC - identified cases

#+BEAMER: \tiny

| x  | aX | cX | eX | aY | cY | eY | ra | rc | re | b1 | b2 | g1 | Id |
|----|----|----|----|----|----|----|----|----|----|----|----|----|-------------|
| fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | No         |
| **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **fr** | **0** | **fr** | **fr** | **fr** | **Yes**         |
| fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | fr | 0  | fr | Yes         |
| fr | fr | fr | fr | fr | fr | fr | fr | 0  | fr | fr | fr | fr | Yes         |
| fr | fr | 0  | fr | fr | 0  | fr | fr | 0  | fr | fr | fr | fr | No          |
| fr | fr | fr | fr | fr | 0  | fr | fr | 0  | fr | fr | fr | fr | Yes         |
| fr | fr | 0  | fr | fr | fr | fr | fr | 0  | fr | fr | fr | fr | No          |

#+ATTR_LATEX: :height 150px :align center
[[/home/luis/Desktop/2024-Boulder/graphs/mrdoc1_re.png]]


*** MR-DoC2, adding bidirectional relationships

**** Model specification                                         :B_block:
:PROPERTIES:
:BEAMER_col: 0.6
:BEAMER_env: block
:END:


[[/home/luis/Desktop/2024-Boulder/graphs/mrdoc2_b2_b4.png]]

**** Modified MR-DOC
:PROPERTIES:
:BEAMER_col: 0.4
:END:


#+BEAMER: \small

- Path diagram of the MR-DoC2 model for an individual. [cite: @castro-de-araujoMRDoC2BidirectionalCausal2023]
- The model includes the effects of additive genetic (A), common environment (C) and unique environment (E) factors for both X and Y, and their effects may correlate.


*** MR-DoC2 in more detail

#+ATTR_LATEX: :height 210px :align center
[[/home/luis/Desktop/2024-Boulder/graphs/mrdoc2_forward.png]]

*** MR-DoC2 in more detail

#+ATTR_LATEX: :height 210px :align center
[[/home/luis/Desktop/2024-Boulder/graphs/mrdoc2_reverse.png]]

*** Comments on limitations and strengths  [cite: @castro-de-araujoPowerMeasurementError2023]


- MR-DoC g1 is biased if modeled re = 0  (or cov(E1, E2) = 0), when re is *not equal* 0 in the data.
- MR-DoC2 requires very large sample sizes to detect g1, g2
- MR-DoC2 g1, g2 unbiased in the presence of measurement error

** Practical

*** Copying files

#+begin_src bash :eval no :exports both
# Make sure you are in your home folder by typing:
pwd

# Create a directory to hold today’s work by typing:
mkdir mrdoc

# Change your directory to the new folder:
cd mrdoc

# Copy files, don't forget the dot at the end
cp /faculty/luis/2024/mrdoc/* .

#+end_src

*** Practical - Implementation notes

**** Beta matrix
#+BEAMER: \small

#+begin_src R :eval no :exports both
 BE <- mxMatrix(name = "BE", type = "Full",nrow=3,  ncol = 3, byrow = TRUE,
           labels = c(NA,   "g2", "b1",
                      "g1", NA,   "b2",
                      NA,   NA,   NA),
           free = c(FALSE, FALSE, TRUE,
                    TRUE,  FALSE, TRUE,
                    FALSE, FALSE, FALSE),
           dimnames = list(c("X", "Y", "iX"),
                           c("X", "Y", "iX")))

#+end_src

*** Practical - Implementation notes

**** A, C, E variances
#+BEAMER: \small


#+begin_src R :eval no :exports both
# ACE decomposition
A <-  mxMatrix(name = 'A', type='Symm', nrow=3,ncol = 3,byrow = TRUE,
           labels=c("ax2",  "covA", NA,
                    "covA", "ay2",  NA,
                    NA,     NA,     "sigma_x"),
           free=c(TRUE, TRUE, FALSE,
                  TRUE, TRUE, FALSE,
                  FALSE,FALSE,TRUE),
           dimnames = list(c("X", "Y", "iX"),
                           c("X", "Y", "iX")))
#+end_src

*** Practical - Implementation notes

**** A filter matrix is required to trop PRSs from twin 2 in MZs

#+BEAMER: \small

#+begin_src R :eval no :exports both
  # The filter matrix is used to remove the PRS from MZs,
  # if we kept it the matrix would become redundant resulting
  # in Hessian not positive
  filter <- mxMatrix(name = 'filter', type='Full', nrow=5, ncol=6, free=FALSE,
           byrow = TRUE,
           values=c(1,0,0,0,0,0,
                    0,1,0,0,0,0,
                    0,0,1,0,0,0,
                    0,0,0,1,0,0,
                    0,0,0,0,1,0))
#+end_src


*** Practical - Implementation notes

#+BEAMER: \small

- In the script you will find the pipe operator from R base =|>=, this is done to achieve concise blocks of code while still being expressive.
- The idea is that the resulting object from one instruction is passed on to the next instruction. Example:

#+begin_src R :eval no :exports both
unrel4 <- unrel3 |>
  omxSetParameters(name = "no_causal",  label="g1", free = FALSE,
                           values = 0) |>
  mxRun()
#+end_src

- In the case above, =omxSetParameters()= returns a model with modified parameters and this model is then passed to =mxRun()=, which returns the same model after estimation to the object =unrel4= using the assignment operator =<-=.


*** Copying files

#+begin_src bash :eval no :exports both
# Make sure you are in your home folder by typing:
pwd

# Create a directory to hold today’s work by typing:
mkdir mrdoc

# Change your directory to the TwinFacMod folder:
cd mrdoc

# Copy files, don't forget the dot at the end
cp /faculty/luis/2024/mrdoc/* .

#+end_src


*** Practical sections

Aims:

  1. How to setup a simulation in OpenMx using mxGenerateData
  2. How to specify a two-stage least squares test in OpenMx
  3. Check that MR-DoC recovers the same estimates from 2sls test
  4. Check that in the presence of horizontal pleiotropy estimates are biased  in the 2sls test

The script will exemplify four scenarios:

  - no pleiotropy between the instrument and the outcome (Scenario 1),
  - where there is pleiotropy (Scenario 2),
  - presence of a bidirectional causal effect (Scenario 3),
  - absence of a  causal effect (Scenario 4)

*** Copying files

#+begin_src bash :eval no :exports both
# Make sure you are in your home folder by typing:
pwd

# Create a directory to hold today’s work by typing:
mkdir mrdoc

# Change your directory to the TwinFacMod folder:
cd mrdoc

# Copy files, don't forget the dot at the end
cp /faculty/luis/2024/mrdoc/* .

#+end_src



*** Practical

**** MR-DoC1 spec
:PROPERTIES:
:BEAMER_col: 0.5
:END:

[[/home/luis/Desktop/2024-Boulder/graphs/mrdoc1.png]]

**** IV regression SEM spec
:PROPERTIES:
:BEAMER_col: 0.5
:END:

[[file:/home/luis/Desktop/2024-Boulder/graphs/maydeu-onyx.png]]


*** Summary and take-home message
**** Conclusions

- 2sls and IV-SEM does not recover the true values set at the simulation in the presence of horizontal pleiotropy (simulation with b2).

- 2sls and IV-SEM does not recover the true values set at the simulation in the presence of indirect pleiotropy (from PS1 to trait 2 via rf * b3, or from PS2 to trait 1 via rf * b1).