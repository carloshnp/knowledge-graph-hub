# Materials Science & Engineering: Structure, Properties, Processing & AI-Accelerated Materials Engineering

Automated DOI and metadata verification checks ran across 536 source-pack rows mapping to 516 distinct global ledger entries. Reviewers then ran URL deduplication, read-status reconciliation, Weight of Evidence appraisal, and Analysis of Competing Hypotheses synthesis. Automated style and citation checks completed alongside an independent quality audit. Exactly 320 row-level entries (311 distinct ledger IDs) were read in full. Another 216 row-level entries (205 distinct ledger IDs) were verified via metadata and DOI records without full-text reading, so findings leaning on unread records carry explicit methodological caveats.

## 1. Executive Architecture, Corpus Verification, and Epistemic Governance

### 1.1 Corpus Verification, Read-Status Transparency, and Coverage Architecture

Mechanical deduplication maps 536 table rows across six thematic source packs onto 516 distinct global ledger entries and 512 normalized unique URLs (documented). Separating row counts, distinct IDs, and normalized URLs prevents double-counting 20 canonical works that appear in two packs. That separation also flags case-sensitive URL duplicates, including [18] with [395] for Hohenberg and Kohn (1964). Similarly, [19] pairs with [396] for Kohn and Sham (1965), so both papers inherit read-verified status.

Read-status tracking distinguishes full methodological inspection from bibliographic checking. Exactly 320 row-level entries (311 distinct ledger IDs) were read in full. By contrast, 216 row-level entries (205 distinct ledger IDs) were verified through DOI and publisher metadata only (documented). Metadata checks confirm authors, venues, titles, and identifiers. They cannot detect table-level errata, suppressed negative controls, or mislabeled figures inside an unread paper. Findings relying mainly on unread records, such as nickelate studies [259], [260], and [281], therefore carry explicit methodological downgrades.

| Thematic Pack Scope | Table Rows | Read Rows | Unread Rows | Coverage Role |
| :--- | ---: | ---: | ---: | :--- |
| Foundations, crystallography, and defects | 88 | 33 | 55 | Continuum tensors, space groups, defects |
| Thermodynamics, CALPHAD, and kinetics | 89 | 84 | 5 | Gibbs, sublattices, diffusion, phase-field |
| Mechanics, failure, and functional properties | 90 | 57 | 33 | Elasticity, fracture, power, magnetism |
| Characterization and engineering classes | 94 | 40 | 54 | Ptychography, XPS, alloys, energy storage |
| Processing, AM, and ICME | 95 | 67 | 28 | Solidification, LPBF, circular metallurgy |
| Computational, AI, and disconfirming audits | 80 | 39 | 41 | DFT, uMLIPs, SDLs, retractions, bias |
| Total (reconciled corpus) | 536 | 320 | 216 | 516 distinct IDs, 512 normalized URLs |

Voice composition across the 536 rows reflects a literature-heavy engineering domain (documented). It comprises 503 formal academic records, 18 grey-official anchors, 8 grey-independent evaluations, and 7 grey-practitioner artifacts. Official standards anchor measurement validity, led by ASTM E399-23 for fracture toughness [199] and ASTM G102-23 for corrosion rates [216]. The NIST X-ray Photoelectron Spectroscopy Database SRD 20 [289] anchors surface chemical states. Broader reproducibility context draws on the Nature researcher survey [502] and Sholl's 2026 follow-up audit reiterating Agrawal et al.'s (2020) finding that 89% of 130 sampled MOFs lacked replicate synthesis [511].

Confidence in this verification baseline is high. Mechanical scripts audited every row-to-ledger link, URL normalization step, and read-status flag directly on disk. That judgment assumes publisher DOI and URL records remain stable over time. Discovering more than 2% broken DOIs or misclassified read flags in a spot audit would falsify this baseline. Domain-specific DFT, uMLIP, additive manufacturing, and battery evaluations appear in Sections 04 through 07.

### 1.2 Ten-Layer Curriculum Topology, Tracks, and Owned-Library Integration

The v3.0.0 knowledge graph organizes 100 curriculum nodes across 10 layers totaling 1,530 estimated study hours (documented). Ninety-five nodes form the core curriculum, spanning mathematical foundations through AI-accelerated materials engineering. Five optional deepening nodes cover group theory and tensors (`L0.T1`), Onsager thermodynamics (`L0.T2`), many-body Green's functions (`L0.T3`), finite-strain mechanics (`L0.T4`), and Langevin fluctuation-dissipation theory (`L0.T5`). Node counts across layers stay balanced: L0 holds 13, L1 holds 9, L2 holds 8, L3 holds 10, and L4 holds 10. Layers L5 through L9 hold 9, 9, 11, 10, and 11 nodes respectively.

Explicit dependency typing converts a bibliography into an executable prerequisite graph with 306 directed edges (documented). Those edges comprise 136 hard prerequisites, 143 soft prerequisites, and 27 theoretical bridges. Hard prerequisites enforce causal mathematical ordering. Advanced modules such as CALPHAD sublattices, laser powder-bed fusion keyhole fatigue, and equivariant graph potentials inherit physical invariants rather than disconnected recipes. This structure follows Olson's processing-structure-properties-performance framework [418] and the National Research Council ICME blueprint [419].

Six curated learning tracks slice the directed acyclic graph for distinct engineering profiles, each transitively closed under hard prerequisites (documented). The full bottom-up track spans all 95 core nodes. Specialist tracks cover structural metallurgy and mechanics (56 nodes) and characterization, processing, and manufacturing (48 nodes). The remaining tracks cover computational and AI materials (35 nodes), polymers, composites, and ceramics (35 nodes), and functional and energy materials (34 nodes).

Nine locally owned reference books connect directly to core nodes (`B01`, `B02`, `B05`, `B06`, `B08`, `B13`, `B22`, `B29`, and `B30`) (documented). These volumes supply offline anchors for university proofs (`B01`), linear algebra (`B02`), probability (`B05`), and information theory (`B06`). They also cover experimental design (`B08`), Python data structures (`B13`), machine-learning generalization (`B22`), and graph neural networks (`B29`, `B30`). That local shelf creates a deliberate coverage skew. It contains no dedicated physical metallurgy, ceramic sintering, or CALPHAD monograph. External peer-reviewed literature and open databases fill those gaps throughout Sections 02 through 07.

| Book ID | Core Topic Covered Locally | Mapped Layers | Primary Gap Filled Externally |
| :--- | :--- | :--- | :--- |
| `B01`, `B02` | Proofs and spectral linear algebra | L0, L4 | Continuum Voigt and crystal tensors |
| `B05`, `B06`, `B08` | Statistics, Bayes, and factorial DoE | L0, L6, L8, L9 | Chemical thermodynamics and metrology |
| `B13`, `B22`, `B29`, `B30` | Python algorithms, ML, and GNNs | L0, L9 | Equivariant tensor products, DFT, CALPHAD |

Static directed graphs also carry a conceptual limitation. They risk implying purely linear mastery, whereas real materials engineering runs cyclically. Processing shapes microstructure, characterization updates thermodynamic priors, and service failure redirects alloy design. Confidence in these architectural counts is high because mechanical scripts read every node, edge, track, and book link from `data/node-registry.json`. Discovering a circular hard-prerequisite cycle or an unmapped owned book would falsify those claims.

### 1.3 Evidence Appraisal, Origin-Cluster Anti-Woozle Audit, and Frontier Synthesis

Separating independent physical evidence from citation echoes is essential in fast-moving materials research. One hundred twenty-five load-bearing primary sources underwent Gough Weight of Evidence appraisal across rigor, fitness, and context (documented). Grouping them into 68 distinct Origin Clusters (`O1` through `O52` plus 16 sub-clusters) collapses dependent papers, corrections, news summaries, and shared dataset lineages. Verdicts therefore turn on diagnostic disconfirming evidence rather than raw publication volume.

Three 2023 to 2026 episodes demonstrate how echo collapse reshapes headline claims. First, DeepMind's GNoME study reporting 2.2 million DFT-stable hulls [438] and its press echoes collapse into origin cluster `O43` (medium weight). Cheetham and Seshadri's independent novelty audit [447] (`O44`, high weight) supplies the decisive counterpoint. Second, the original A-Lab report [444] and its 2026 Nature author correction [448] collapse into one campaign (`O45`). That correction removes "novel" from the title and cuts confirmed syntheses from 41 to 36 (4 inconclusive). It aligns with Leeman et al.'s PRX Energy audit [446] (`O46`, high weight), which classifies roughly two-thirds of the 43 products as likely known disordered solid solutions. Third, viral LK-99 coverage and a Nature news summary [512] collapse onto three physical refutations ([508], [509], [510]) in cluster `O51`. Single-crystal insulating diamagnetism [509] outweighs social-media claims.

| Frontier Debate | Refuted Strong Claim | Prevailing Qualified Verdict | Section |
| :--- | :--- | :--- | :--- |
| AI discovery and SDLs | Fully autonomous brand-new discovery | Human-in-the-loop acceleration; inflated ordered-cell novelty [446], [447], [448], [449] | 07 |
| Universal MLIPs | Zero-shot drop-in DFT replacement | Phonon and fine-tuned utility; OOD softening and drift persist [467], [469], [477] | 07 |
| DFT functional fidelity | Code noise drives hull errors | Codes agree under 1 meV/atom; XC and anharmonicity dominate [458], [465], [466] | 07 |
| Metal AM | As-built wrought aerospace parity | Defect tails require HIP, finishing, and XCT qualification [205], [481], [482] | 06 |
| Solid-state Li-metal | Broad 2025 to 2026 EV parity | Fracture, voids, pressure, and cost favor niche starts [344], [345], [491], [496] | 05 |

Broader failure audits round out the epistemic record. Across the 2023 to 2026 frontier, high-weight audits expose distinct error modes: MatterGen training-set overlap [449], universal potential softening [467], and non-conservative force drift [469]. By contrast, Bosoni et al. confirmed sub-meV/atom DFT code precision across 960 all-electron curves [465], separating solver reliability from functional error [458]. Retraction notes for carbonaceous sulfur hydride [513] and lutetium-nitrogen-hydrogen [514] anchor cluster `O52` as high-weight failure evidence, while their original positive claims remain retracted. Dark-reaction machine learning [515] and anthropogenic reagent bias [516] prove that omitting failed experiments degrades synthesis models. Still, conservative clustering discounts genuine internal replication inside large teams such as Meta FAIR (`O41`) or Oxford solid-state batteries (`O33`). Even after correction, A-Lab completed 36 confirmed robotic syntheses in 17 days [444], [448]. Confidence in this synthesis is high because read peer-reviewed audits, official corrections, and multi-suite benchmarks support each verdict. Prospective demonstrations overturning two or more competing-hypothesis verdicts would falsify it.


## 2. Foundations, Crystallography, and Defect Physics

### 2.1 Symmetry Tensors, Quantum Foundations, and Continuum Anchors

Crystal property anisotropy shrinks sharply before any atomistic energy calculation begins. Neumann's principle requires every macroscopic property tensor to remain invariant under the crystal's point-group symmetry [5]. For fourth-rank linear elastic stiffness $\mathbb{C}_{ijkl}$, minor and major index symmetries leave 21 independent constants in triclinic crystals. Cubic symmetry reduces those 21 constants to 3 ($C_{11}$, $C_{12}$, $C_{44}$), and isotropy leaves 2 independent moduli (documented). Mehrabadi and Cowin formalized the spectral eigentensors of linear anisotropic elasticity [6]. Helnwein then showed why legacy Voigt notation distorts tensor inner products while isometric Mandel (Kelvin) compression preserves them exactly [7].

A computed walkthrough using illustrative textbook reference inputs for cubic copper ($C_{11} = 168.4\ \text{GPa}$, $C_{12} = 121.4\ \text{GPa}$, $C_{44} = 75.4\ \text{GPa}$) quantifies that metric distortion. Voigt notation omits the $\sqrt{2}$ basis scaling required for symmetric shear components, so it places $C_{44}^V = 75.4\ \text{GPa}$ on the shear diagonal. Mandel notation multiplies each symmetric shear basis vector by $\sqrt{2}$, yielding $C_{44}^M = 2 C_{44} = 150.8\ \text{GPa}$ on the lower diagonal block (computed). Computing the squared Frobenius norm across the full fourth-rank tensor confirms exact isometry:

$$
\begin{aligned}
\|\mathbb{C}\|_F^2 &= 3 C_{11}^2 + 6 C_{12}^2 + 12 C_{44}^2 \\
                   &= 3(168.4)^2 + 6(121.4)^2 + 12(75.4)^2 \\
                   &= 85075.68 + 88427.76 + 68221.92 = 241725.36\ \text{GPa}^2
\end{aligned}
$$

The Mandel matrix matches this exact norm because $3(2 C_{44})^2 = 68221.92\ \text{GPa}^2$, giving $\|\mathbb{C}^M\|_F = \|\mathbb{C}\|_F = 491.66\ \text{GPa}$. By contrast, the unscaled Voigt matrix contributes only $3(75.4)^2 = 17055.48\ \text{GPa}^2$ from shear, lowering $\|\mathbb{C}^V\|_F^2$ to $190558.92\ \text{GPa}^2$ ($\|\mathbb{C}^V\|_F = 436.53\ \text{GPa}$). Voigt notation therefore undercounts the squared tensor norm by $51166.44\ \text{GPa}^2$, or 21.17% (computed). The corresponding Zener anisotropy ratio compares $\{100\}\langle 010\rangle$ shear stiffness against $\{110\}\langle 1\bar{1}0\rangle$:

$$
A_Z = \frac{2 C_{44}}{C_{11} - C_{12}} = \frac{2(75.4\ \text{GPa})}{168.4\ \text{GPa} - 121.4\ \text{GPa}} = \frac{150.8}{47.0} = 3.21
$$

Electronic structure and transport foundations rest on parallel variational and near-equilibrium theorems. Hohenberg and Kohn proved that the ground-state electron density uniquely determines the external potential [18] (read via URL-case duplicate [395]). Kohn and Sham mapped the interacting problem onto self-consistent single-particle equations [19] (read via [396]). Near equilibrium, Onsager established reciprocal symmetry ($L_{ij} = L_{ji}$) between coupled thermodynamic fluxes and forces [23]. Finite-strain continuum mechanics anchors large deformations [27], while Kramers derived activated barrier-escape rates for atomic jumps [28].

Legacy heuristics and linear laws break cleanly outside their derivations. Pauling's ionic radius-ratio rules spanning 0.155 to 1.000 (documented, [17]) fail on covalent, $d$-orbital, and polarizable solids where directional bonding beats hard-sphere packing. Onsager reciprocity [23] breaks far from equilibrium during rapid solidification or laser melting. Exact Kohn-Sham theory [19] lacks a universal exchange-correlation functional, shifting practical error to approximations examined in Section 07.

Confidence in these foundations is high because century-old mathematical physics converges with modern tensor and DFT verification. The primary caveat is that [5], [6], [7], [17], [23], and [28] remain metadata-verified rather than read in full. A crystal violating Neumann symmetry without hidden magnetic or spin-space breaking would falsify this baseline.

### 2.2 Crystallography, Space Groups, and the Spin-Space-Group Expansion

Classical classification across the 230 three-dimensional crystallographic space groups anchors everyday solid-state physics. International Tables for Crystallography, Volume A codifies Wyckoff positions, symmetry operators, and reflection conditions [37]. The Bilbao Crystallographic Server turns those tables into live online engines for irreducible representations, phase-transition subgroups, and tensor symmetry [38], [39]. High-throughput computational pipelines rely heavily on `spglib` ([41], repository [42]) to standardize cells under numerical tolerances. They pair it with `pymatgen` ([43], repository [44]) to automate structure handling, convex hulls, and Brillouin-zone paths.

Conventional relativistic classification expands the 230 space groups to 1,651 Shubnikov magnetic space groups. It locks spin rotations strictly to real-space lattice rotations and time reversal. That lock-step assumption fits crystals with strong spin-orbit coupling. However, it conceals extra symmetries inside light-element or weakly spin-orbit-coupled magnetic compounds. When spin-orbit coupling is negligible, the nonrelativistic Hamiltonian lets spin rotations act independently of real-space lattice operations.

Two independent Physical Review X studies in 2024 completed the formal expansion to spin space groups (SSGs). Xiao et al. derived the full SSG classification and mapped symmetry-enforced degeneracies across collinear and noncollinear magnets [47]. In the companion paper, Chen et al. delivered enumeration rules and co-representation theory linking SSG operations to momentum-dependent spin splitting [48]. Together, these tables explain how zero-net-moment collinear magnets break Kramers spin degeneracy across broad regions of reciprocal space.

That expansion aligns directly with altermagnetism. Smejkal, Sinova, and Jungwirth defined altermagnetism as a third collinear magnetic phase combining compensated sublattice moments with alternating $d$-, $g$-, or $i$-wave spin splitting [238]. In an ordinary collinear antiferromagnet, inversion or lattice translation connects opposite-spin sublattices, enforcing spin degeneracy at every wavevector. In an altermagnet, rotation or glide symmetry maps one sublattice onto the other, lifting Kramers degeneracy in alternating momentum-space lobes without net magnetization. Direct angle-resolved photoemission spectroscopy (ARPES) by Krempasky et al. confirmed this nonrelativistic spin splitting in hexagonal MnTe [239]. Their observation proved that SSG co-representations predict measurable electronic structures rather than abstract symmetries. Spintronic device metrics and room-temperature metallic candidates follow in Section 04.

Static crystallographic frameworks still carry clear operational limits. Both classical space groups and SSGs assume periodic, ordered unit cells at rest. They mask substitutional disorder, defect clustering, thermal vibrations, and surface or interface reconstructions. Automated software introduces tolerance traps as well. Default `StructureMatcher` tolerances inside `pymatgen` [43] can collapse distinct polymorphs or split disordered variants. Cheetham and Seshadri flagged this deduplication pitfall in their audit of high-throughput crystal discovery [447], analyzed in Section 07.

Confidence in the spin-space-group expansion is high. Two independent 2024 theory teams [47], [48] aligned cleanly with prior altermagnetism theory [238] and direct ARPES measurements in MnTe [239]. All four primary papers were read in full. The residual caveat is that [37], [41], and [43] were verified by metadata rather than full text, though their companion server and repositories ([38], [39], [42], [44]) were read directly. Finding a nonrelativistic collinear magnet whose measured spin splitting violates the SSG co-representation tables would falsify this classification.

### 2.3 Point Defects, Dislocations, Grain Boundary Complexions, and Short-Range Order

Quantitative defect engineering connects atomic symmetry breaking to macroscopic mechanics and transport. For charged point defects, Freysoldt et al. codified the standard first-principles supercell formalism linking chemical potentials, Fermi levels, and electrostatic corrections [57]:

$$
E^f[X^q] = E_{\text{tot}}[X^q] - E_{\text{tot}}[\text{bulk}] - \sum_i n_i \mu_i + q(E_F + E_{\text{VBM}}) + E_{\text{corr}}
$$

Here $n_i$ counts added or removed atoms of species $i$ with chemical potential $\mu_i$, $q$ is the defect charge state, $E_F$ sits relative to the valence-band maximum $E_{\text{VBM}}$, and $E_{\text{corr}}$ corrects periodic-image artifacts. Kumagai and Oba extended $E_{\text{corr}}$ to anisotropic dielectric tensors via the eFNV scheme [59]. Two recent machine-learning studies accelerate this search past naive local relaxations. Mosquera-Lois et al. predicted symmetry-breaking reconstructions that escape high-symmetry metastable traps [85]. Kiyohara et al. trained models mapping defect structures directly to charged formation energies with consistent Fermi-level alignment [86].

Line defects and interfacial thermodynamics moved steadily away from purely geometric rules. Dislocation theory established independently by Taylor [60], Orowan [61], and Polanyi [62] explains plastic shear far below ideal crystal strength. Read and Shockley modeled low-angle grain boundaries as periodic dislocation arrays below roughly $15^\circ$ misorientation [68], giving $\gamma_{\text{GB}}(\theta) = E_0 \theta (A - \ln \theta)$, where $E_0$ and $A$ reflect elastic constants and core energy. For general high-angle boundaries, Olmsted, Foiles, and Holm surveyed 388 computed FCC boundaries and showed that coincidence-site-lattice (CSL) $\Sigma$ values alone fail to predict boundary energy [74]. Interfacial energy depends on all five macroscopic degrees of freedom plus local bonding and solute chemistry.

Recent experiments confirm that interfaces and concentrated alloys host richer states than static textbooks portray. Cantwell et al. codified grain-boundary complexions as thermodynamically distinct interfacial phases undergoing continuous or first-order transitions [77]. In 2024, Devulapalli et al. observed topological grain-boundary segregation transitions directly in titanium-based alloys [78]. Solute adsorption triggered abrupt structural disconnection rearrangements rather than smooth dilution. In multi-principal-element alloys, Han et al. reported ubiquitous chemical short-range order (SRO) modifying stacking-fault energies and dislocation glide resistance [83]. At the mesoscale, Borgi et al. mapped individual subsurface dislocations non-destructively in three dimensions using dark-field X-ray microscopy (DFXM) [88].

Methodological caveats temper each advance. Periodic DFT supercells for charged defects retain residual band-gap alignment and image errors [58], [59]. Machine-learning defect predictors [85], [86] risk missing deep reconstructions outside their training chemistries. In concentrated alloys, quantifying weak SRO intensity by electron diffraction remains disputed because thermal diffuse scattering mimics superlattice reflections.

Confidence in this defect-physics synthesis is high. Read 2024 to 2025 studies in *Science*, *Physical Review Letters*, *Nature Communications*, and *npj Computational Materials* ([78], [83], [85], [86], [88]) converge with established dislocation and boundary literature ([60], [74], [77]). Foundational classics [57], [59], [68], and [74] remain metadata-verified without full-text reading, representing the main bibliographic caveat. A controlled study showing that CSL $\Sigma$ alone predicts general FCC high-angle boundary energies within 10% would falsify this conclusion. Crystal plasticity, Hall-Petch strengthening, and fracture mechanics follow in Section 04.


## 3. Thermodynamics, CALPHAD, Diffusion, and Phase Transformation Kinetics

### 3.1 Gibbs Equilibrium, Compound Energy Formalism, and SGTE CALPHAD Assessments

Gibbs equilibrium theory, Redlich-Kister excess terms, the Compound Energy Formalism (CEF), and the SGTE unary standard anchor multicomponent phase prediction inside assessed binary and ternary domains. Minimizing total Gibbs energy across shared pure-element reference states and ordered sublattices keeps phase boundaries, chemical potentials, and kinetic driving forces thermodynamically consistent. Gibbs codified heterogeneous equilibrium in 1878, deriving chemical-potential equality ($\mu_i^\alpha = \mu_i^\beta$), tangent-plane stability, and the phase rule [89]. Modern CALPHAD solvers minimize parameterized free-energy surfaces fitted jointly to calorimetry, phase-boundary measurements, and first-principles energies.

Solution models scale from ideal mixing to chemically ordered phases. Hildebrand captured non-zero mixing enthalpy via regular solutions [93], and Redlich and Kister introduced the temperature-dependent polynomial excess Gibbs expansion $G_m^{\mathrm{ex}} = x_A x_B \sum_v L_v(T)(x_A - x_B)^v$ standard for disordered solutions [94]. When liquid alloys or slags show strong short-range ordering, the Modified Quasichemical Model treats pair-exchange reactions explicitly [97]. For ordered intermetallics, ceramics, and interstitial solutions, Sundman and Agren built a generalized sublattice model [95] codified by Hillert as the CEF [96], expressing molar Gibbs energy via sublattice site fractions and end-member energies.

Shared unary baselines, written $G(T)-H^{\mathrm{SER}}$, enable consistent multicomponent extrapolation. Dinsdale compiled the SGTE unary database [103], anchoring commercial suites including Thermo-Calc/DICTRA [106] and FactSage [107]. Open-source codes reproduce these workflows transparently. OpenCalphad provides a free Fortran solver for CEF and quasichemical databases [108], [117]. In Python, pycalphad enables symbolic Gibbs modeling and equilibrium minimization [109], [115], while ESPEI applies Bayesian Markov chain Monte Carlo (MCMC) sampling to propagate parameter uncertainty onto phase boundaries [110], [116].

Legacy thermodynamic databases carry three practical limits. Standard commercial files omit explicit uncertainty bands unless refitted with Bayesian frameworks like ESPEI [110]. Extrapolations into unassessed corners of high-entropy alloys (HEAs) accumulate unquantified errors, echoing Miracle and Senkov's critique of ideal-solution rules [315]. Polynomial SGTE unary functions extrapolated below $298\,\mathrm{K}$ also violate third-law entropy curvature requirements.

A computed binary A-B walkthrough at fixed pressure ($P=1\,\mathrm{atm}$) links parameterization to phase stability. By the isobaric phase rule $F=C-P+1$ with $C=2$, single-phase liquid gives $F=2$, a two-phase $L+\alpha$ tie-line gives $F=1$, and a three-phase eutectic ($L\leftrightarrow\alpha+\beta$) fixes $F=0$. Modeling the liquid with an illustrative symmetric reference input $L_0=+12.0\,\mathrm{kJ\,mol^{-1}}$ and $L_1=0$ (not new experimental data) yields:

$$G_m^L(x_B,T)=x_AG_A^0(T)+x_BG_B^0(T)+RT(x_A\ln x_A+x_B\ln x_B)+x_Ax_B[L_0+L_1(x_A-x_B)]$$

Setting $\partial^2G_m^L/\partial x_B^2=RT/(x_Ax_B)-2L_0=0$ at $x_A=x_B=0.5$ gives a computed spinodal onset at $T_c=L_0/(2R)=721.6\,\mathrm{K}$ ($R=8.3145\,\mathrm{J\,mol^{-1}\,K^{-1}}$). At $600\,\mathrm{K}$, equiatomic curvature reaches $-4.05\,\mathrm{kJ\,mol^{-1}}$, giving spinodal bounds at $x_B=0.295$ and $0.705$ and wider common-tangent binodal bounds at $x_B=0.169$ and $0.831$. Between the binodal and spinodal compositions, phase separation remains metastable and requires nucleation. Inside the spinodal bounds, decomposition proceeds spontaneously without a nucleation barrier. In pycalphad and ESPEI, posterior MCMC draws replace point estimates to map parameter covariance directly onto predicted solvus and solidus bands.

Confidence in the Gibbs, CEF, and SGTE framework inside assessed binaries and ternaries is high. Century-scale theory and directly read open-source engines [89], [96], [103], [108], [109], [110] support that judgment. Systematic violations of common-tangent equilibrium inside verified binary or ternary databases would falsify it. Automated finite-temperature workflows follow next; DFT functional errors reside in the computational modeling section.

### 3.2 Next-Generation Computational Thermodynamics: Zentropy, DFTTK, and Differentiable CALPHAD

Between 2024 and 2026, computational thermodynamics pivoted toward automated first-principles free-energy pipelines, recursive entropy theory, and auto-differentiable CALPHAD solvers. Pairing quasiharmonic Helmholtz calculations and differentiable optimizers with machine-learning potentials removes manual fitting bottlenecks across complex alloys. Nevertheless, independent multi-laboratory validation against industrial multicomponent solidus curves remains incomplete.

Classic DFT-to-CALPHAD coupling relied on cluster expansions and special quasirandom structures in the Alloy Theoretic Automated Toolkit (ATAT) to evaluate metastable end-members and disordered mixing enthalpies [113]. Recent software automates the finite-temperature layer. Hew et al. released DFTTK in 2025 to automate quasiharmonic Helmholtz free energies $F(V,T)=E_0(V)+F_{\mathrm{vib}}(V,T)+F_{\mathrm{el}}(V,T)$, combining static ground-state energies with lattice-phonon and thermal-electronic excitations [122]. In parallel, Liu's 2024 Zentropy monograph united quantum DFT microstate partition functions with recursive statistical mechanics across scales [118]. Rather than treating entropy solely at the ground-state crystal level, Zentropy sums weighted microstate entropies alongside the Boltzmann configurational entropy over competing magnetic or structural configurations. Its 2026 Python implementation, pyzentropy, automates those recursive entropy sums for finite-temperature phase transitions [123].

Replacing DFT calls with universal machine-learning interatomic potentials (uMLIPs) cuts screening cost dramatically. Zhu, Sariturk, and Arroyave benchmarked zero-shot uMLIPs inside ATAT-to-CALPHAD pipelines for complex binary and ternary alloys in 2025, demonstrating major speedups alongside chemistry-dependent errors [119]. Small static energy shifts can alter predicted mixing tendencies and compound stability significantly when propagated across tie-lines. Related studies predict unassessed liquid Redlich-Kister parameters with neural networks [121] and survey broader ML acceleration of CALPHAD free energies in data-scarce alloys [124]. Optimization also moved beyond derivative-free searches. Analytical gradient fitting [120] and Zhang et al.'s 2026 auto-differentiable CALPHAD preprint [125] differentiate phase-equilibrium residuals directly instead of relying on noisy finite differences, connecting thermodynamic assessment seamlessly to gradient-based machine-learning ecosystems.

Three caveats restrain turnkey claims. First, several core advances share Penn State lineage under Zi-Kui Liu, including pycalphad [109], ESPEI [110], Zentropy [118], DFTTK [122], pyzentropy [123], and the auto-differentiation preprint [125]. Shared tooling creates correlated benchmark priors instead of independent validations. Second, quasiharmonic DFTTK workflows omit explicit high-temperature vibrational anharmonicity and thermal vacancies near melting. Grabowski et al. showed those terms shift aluminum stability approaching its melting point [466]. Third, zero-shot uMLIPs substituted into ATAT [119] inherit potential-energy-surface and phonon softening documented by Deng et al. [467] unless fine-tuned.

Confidence in this methodological transition is moderate. All core 2024 to 2026 sources were read directly and align conceptually, yet several remain preprints or single-group frameworks lacking blind, multi-laboratory database round-robins. Independent blind benchmarks showing zero-shot uMLIP-CALPHAD matching assessed experimental solidus curves within $15\,\mathrm{K}$ across multicomponent systems would falsify the zero-shot caution. General uMLIP architecture benchmarks, force-conservation proofs, and high-pressure equation-of-state tests live in the computational and AI materials section.

### 3.3 Diffusion Regimes, Non-Classical Nucleation, and Physics-Informed Phase Transformations

Classical continuum kinetic theories retain rigorous validity inside their transport assumptions, while non-classical attachment pathways and 2025 to 2026 physics-informed machine-learning operators extend reach to concentrated alloys. Embedding governing partial differential equation (PDE) residuals inside neural operators cuts inverse-diffusion sampling and phase-field inference cost without sacrificing mass conservation or driving-force physics.

Bulk interdiffusion follows Darken's linkage of intrinsic fluxes, Kirkendall marker shift, and thermodynamic factor, reviewed by Sridhar [131]. At lower temperatures where short-circuit paths dominate, Fisher's slab model [132], Whipple's exact contour solution [133], and Harrison's Type-A, Type-B, and Type-C regimes [134] govern grain-boundary penetration. Mishin and Herzig integrated these regimes with solute segregation and atomistic barriers [135]. For multicomponent alloys, Andersson and Agren formulated Onsager atomic-mobility transport [136], powering DICTRA moving-boundary simulations [137].

Microstructure evolution couples transport to nucleation, decomposition, and coarsening. Classical nucleation theory (CNT) derives critical radii and barriers for monomer addition [138], [139]. Inside spinodal regimes ($\partial^2f/\partial c^2<0$), Cahn and Hilliard derived the diffuse-interface gradient-energy functional [162], predicting barrierless uphill diffusion [163]. Allen and Cahn modeled non-conserved order parameters [414], synthesized with conserved fields by Chen [167]. Late-stage capillary coarsening follows Lifshitz-Slyozov-Wagner scaling [164], [165]. Scalable adaptive-mesh solvers such as MOOSE [416] and PRISMS-PF [417] execute these coupled PDEs. Experimentally, Park et al. (2024) demonstrated periodic spinodal decomposition creating double-strengthened medium-entropy alloys [168].

Recent studies widen theoretical and numerical scope. Non-classical pathways bypass CNT monomer addition when dense precursors or oriented particle attachment dominate, as reviewed by De Yoreo et al. [144]. In 2026, Wu et al. simulated liquid condensation clusters nucleating below bulk liquid density [172]. On the ML side, ML-DiCE estimates diffusivities in conventional alloys [170], and Sadhu, Bhattacharyya, and Paul (2025) paired strategic diffusion couples with physics-informed neural networks (PINNs) to extract wide-range NiCoFeCrMn diffusivities [171]. In 2026, Chen, Chen, and Ma's PF-PINO preprint embedded Cahn-Hilliard and Allen-Cahn residuals into a neural operator [173]. Separately, Huang, Zhou, and Wang built DefectGNN to unify vacancy thermodynamics and kinetics in Nb-Mo-Ta alloys [174].

Key limits remain. Non-classical nucleation lacks universal closed-form rate constants comparable to CNT [144], [172]. Early PF-PINO surrogates [173] also lack proven out-of-distribution generalization under stiff elastic misfit and abrupt topology shifts versus MOOSE [416] and PRISMS-PF [417].

Confidence in this kinetic synthesis is moderate overall. Classical transport and phase-field laws merit high confidence, whereas 2025 to 2026 PINN, PF-PINO, and DefectGNN extensions carry moderate adequacy pending cross-alloy industrial validation. Unphysical mass drift or diffusivity errors above $20\%$ in blind out-of-composition NiCoFeCrMn or refractory tests would falsify surrogate reliability. Applied solidification instabilities and sintering maps appear in the processing section.


## 4. Mechanical Behavior, Failure Mechanics, and Functional Property Frontiers

### 4.1 Elasticity, Crystal Plasticity, and Grain-Size Strengthening Budgets

High-throughput DFT elastic libraries and crystal-plasticity finite-element platforms model anisotropic stiffness and slip kinetics reliably down to roughly $20\,\mathrm{nm}$ grain sizes. Above that scale, classical Hall-Petch and Orowan laws combine cleanly into quantitative yield budgets before inverse Hall-Petch softening emerges below $10$ to $15\,\mathrm{nm}$. Macroscopic yield stress reflects the lowest resolved stress needed to overcome lattice friction, grain-boundary pile-ups, solute pins, and non-shearable precipitates. Below $10$ to $15\,\mathrm{nm}$, grain-boundary sliding and interfacial diffusion displace intragranular pile-ups, reversing strengthening.

Continuum elasticity rests on rigorous averaging and stability bounds. Hill proved that Voigt uniform-strain and Reuss uniform-stress averages rigorously bracket effective polycrystalline moduli [175]. Ranganathan and Ostoja-Starzewski introduced the universal elastic anisotropy index $A^U=5(G_V/G_R)+(K_V/K_R)-6\ge0$, generalizing the cubic Zener ratio to arbitrary symmetries [176]. Mouhat and Coudert codified necessary and sufficient Born stability criteria enforcing positive definiteness of the stiffness matrix across all 11 Laue classes [177]. Building on those checks, de Jong et al. launched a high-throughput DFT elastic library of 1,181 inorganic crystals inside the Materials Project [178]. For macroscopic plastic flow, Hill generalized von Mises yielding to orthotropic anisotropic sheets [180], while Bishop and Hill established rigid-plastic polycrystal yield vertices defining the random FCC Taylor factor ($M\approx3.06$) [181]. Roters et al. surveyed multiscale crystal-plasticity finite-element modeling (CP-FEM) laws [184] (metadata-verified, not read in full), implemented operationally in DAMASK [420].

Dislocation-obstacle models aggregate grain boundaries, solutes, and precipitates. Hall established inverse-square-root grain-size scaling ($\sigma_y=\sigma_0+k_yd^{-1/2}$) in mild steel [185], and Cordero, Knight, and Schuh compiled six decades of pure-metal Hall-Petch data quantifying locking-parameter scatter and texture effects [187]. Below $10$ to $15\,\mathrm{nm}$, Schiotz, Di Tolla, and Jacobsen simulated nanocrystalline softening via grain-boundary sliding [186] (metadata-verified, not read in full). Solute hardening shifts from Fleischer's dilute point-pinning scaling ($c^{1/2}$) [188] to Labusch's concentrated statistical scaling ($c^{2/3}$) [189]. For aged alloys, Kelly and Nicholson linked precipitate microstructures to the transition from coherent particle shearing to Orowan looping [190].

A computed yield-strength budget for peak-aged aluminum compares superposition rules. We adopt illustrative reference inputs, not measured coupons: $\sigma_0=35\,\mathrm{MPa}$, $k_y=0.08\,\mathrm{MPa\,m^{1/2}}$, $d=25\,\mu\mathrm{m}$, Taylor factor $M=3.06$, shear modulus $G=26\,\mathrm{GPa}$, Burgers vector $b=0.286\,\mathrm{nm}$, and Poisson ratio $\nu=0.33$. Precipitate diameter is $d_p=10\,\mathrm{nm}$ with edge-to-edge spacing $L=60\,\mathrm{nm}$. The Hall-Petch term computes to $\Delta\sigma_{\mathrm{HP}}=k_y/\sqrt{d}=16.0\,\mathrm{MPa}$. The simplified Ashby-Orowan bypass estimate gives:

$$\Delta\sigma_{\mathrm{Orowan}}=\frac{0.84MGb}{2\pi\sqrt{1-\nu}\,L}\ln\!\left(\frac{d_p}{b}\right)=220.2\,\mathrm{MPa}$$

Linear addition ($\sigma_0+\Delta\sigma_{\mathrm{HP}}+\Delta\sigma_{\mathrm{Orowan}}$) gives $271.2\,\mathrm{MPa}$. Root-sum-square (RSS) superposition ($\sigma_0+\sqrt{\Delta\sigma_{\mathrm{HP}}^2+\Delta\sigma_{\mathrm{Orowan}}^2}$) gives $255.7\,\mathrm{MPa}$. That $15.4\,\mathrm{MPa}$ gap reflects physical differences between independent obstacle planes and cooperative pinning statistics, and it widens sharply whenever both strengthening terms share comparable magnitude. Because Orowan stress scales inversely with spacing $L$, overaging quickly erodes the precipitate budget while grain refinement hits its physical reversal near $10$ to $15\,\mathrm{nm}$ [186].

Linear superposition overpredicts yield strength when shearing competes with Orowan looping, when solute segregation shifts grain-boundary locking factors, or when grain sizes enter the inverse regime below $10$ to $15\,\mathrm{nm}$ [186]. Likewise, DFT elastic libraries [178] inherit Perdew-Burke-Ernzerhof (PBE) softening and overbinding errors that shift calculated stiffness relative to experiment.

Confidence in this elasticity, CP-FEM, and strengthening synthesis is high. Six decades of Hall-Petch measurements [187], benchmarked DAMASK implementations [420], and convergent atomistic softening simulations [186] support the framework. A defect-free pure polycrystalline FCC metal showing monotonic Hall-Petch hardening down to $3\,\mathrm{nm}$ without grain-boundary sliding would falsify the softening boundary. Fracture toughness, fatigue, and creep follow next; additive-manufacturing residual stress anisotropy appears in the processing section.

### 4.2 Fracture Mechanics, Damage-Tolerant Fatigue, and High-Temperature Creep

Linear-elastic fracture mechanics (LEFM), elastic-plastic $J$-integral formulations, and the Paris-Erdogan law reliably bound long-crack structural failure inside small-scale-yielding limits. Under cyclic loading, however, high-cycle fatigue (HCF) life collapses when stochastic defects such as laser powder bed fusion (LPBF) keyhole pores initiate cracks below yield. Lab-optimized near-void-free LPBF Ti-6Al-4V proves that wrought-exceeding fatigue near $1\,\mathrm{GPa}$ remains physically achievable.

Fracture mechanics balances elastic release against crack advance. Griffith derived the brittle surface-energy balance [192], and Irwin introduced the stress-intensity factor $K_I$ governing the $r^{-1/2}$ singularity and linked it to energy release rate via $G=K_I^2/E'$ [194]. Beyond small-scale yielding, Rice formulated the path-independent $J$-integral for elastic-plastic fracture mechanics (EPFM) [195]. Ritchie explained how extrinsic crack-tip shielding creates rising $R$-curves that ease strength-toughness conflicts [197]. Standard plane-strain toughness testing follows ASTM E399-23, enforcing thickness and crack-length limits $B,a\ge2.5(K_{Ic}/\sigma_y)^2$ [199] (metadata-verified, not read in full), while ASTM G102-23 converts electrochemical polarization measurements into standardized corrosion rates [216].

At high homologous temperatures, thermally activated creep governs deformation. Herring derived bulk-lattice diffusional creep scaling linearly with stress and inversely with grain area ($d^{-2}$) [206], while Coble derived grain-boundary diffusional creep scaling as $d^{-3}$ [209]. Because grain-boundary transport grows far faster with grain refinement, Coble creep dominates fine-grained polycrystals at lower temperatures. At higher stresses, Weertman modeled dislocation-climb power-law creep with stress exponents near $4.5$ to $5$ [208]. Engineers extrapolate rupture life across service decades using the Larson-Miller time-temperature parameter [207].

Damage-tolerant fatigue relies on the Paris-Erdogan Stage II law $da/dN=C(\Delta K)^m$ [202]. Because $K=Y\sigma\sqrt{\pi a}$, cycles to failure concentrate nonlinearly in initial flaw size $a_0$ when $m>2$. Synchrotron imaging by Zhao et al. proved that unstable vapor-cavity pinch-off at the moving LPBF keyhole tip traps subsurface gas pores [481]. Reviews by Sanaei and Fatemi [482] and du Plessis et al. [487] (metadata-verified, not read in full) confirm that lack-of-fusion and surface-connected pores dominate HCF scatter even above $99.5\%$ bulk density. Conversely, Qu et al. (2024) achieved near-void-free LPBF Ti-6Al-4V with roughly $1\,\mathrm{GPa}$ fatigue resistance [205] (metadata-verified, not read in full).

A computed Paris-law integration quantifies keyhole-pore sensitivity in LPBF Ti-6Al-4V. Using illustrative LEFM reference inputs ($K_{Ic}=75\,\mathrm{MPa\,m^{1/2}}$, $C=1.0\times10^{-11}\,\mathrm{m\,cycle^{-1}\,(MPa\,m^{1/2})^{-m}}$, $m=3.2$, $Y=0.65$, $\Delta\sigma=400\,\mathrm{MPa}$, and $R=0.1$, so $\sigma_{\max}=444.4\,\mathrm{MPa}$) gives critical flaw radius $a_c=(1/\pi)[K_{Ic}/(Y\sigma_{\max})]^2=21.45\,\mathrm{mm}$. Integrating life from $a_0$ to $a_c$ yields:

$$N_f=\frac{a_c^{1-m/2}-a_0^{1-m/2}}{C(1-m/2)(Y\Delta\sigma\sqrt{\pi})^m}$$

An initial pore of $a_0=25\,\mu\mathrm{m}$ ($\Delta K_0=2.30\,\mathrm{MPa\,m^{1/2}}$) yields a computed life of $283,217$ cycles. Increasing $a_0$ sixfold to $150\,\mu\mathrm{m}$ ($\Delta K_0=5.64\,\mathrm{MPa\,m^{1/2}}$) cuts life to $93,358$ cycles, a $3.0\times$ drop from a single flaw. That extreme sensitivity explains why qualification based solely on average Archimedes density above $99.5\%$ fails to predict high-cycle fatigue scatter [482], [487]. Component lifing must instead bound the upper tail of the pore-size distribution alongside surface roughness and subsurface location.

This integration omits near-threshold crack closure ($\Delta K_{\mathrm{th}}$), short-crack acceleration, overload retardation, and corrosion-fatigue synergy. Furthermore, the $1\,\mathrm{GPa}$ ceiling in Qu et al. [205] reflects small optimized lab coupons and does not transfer to uninspected complex parts carrying lack-of-fusion clusters [482], [487].

Confidence in LEFM, Paris-law tolerance, and defect-tail HCF sensitivity is high. Classic fracture testing [192], [194], [195], [202] converges with synchrotron pore imaging [481], though ASTM E399-23 [199] and Qu et al. [205] remain metadata-verified rather than read in full. Uninspected commercial LPBF builds with pores above $100\,\mu\mathrm{m}$ matching wrought Ti-6Al-4V HCF lower bounds would falsify this limit. Melt-pool physics, residual stresses, and XCT certification belong in the processing section.

### 4.3 Electronic, Wide-Bandgap, Ferroelectric, Altermagnetic, Thermoelectric, and Nickelate Frontiers

Functional-materials progress between 2024 and 2026 shows uneven verification maturity. Wide-bandgap SiC and GaN power electronics, wake-up-mitigated $\mathrm{Hf_{0.5}Zr_{0.5}O_2}$ (HZO) ferroelectrics, extended-plateau SnSe thermoelectrics, and MnTe altermagnets rest on solid experiments. By contrast, ambient-pressure superconductivity above $40\,\mathrm{K}$ in epitaxial $\mathrm{(La,Pr)_3Ni_2O_7}$ films marks a major advance awaiting broader independent replication and stoichiometry control.

Band symmetry and defect chemistry govern transport, polarization, spin splitting, and pairing. Bloch's theorem [217] and Mott correlation gaps [219] underpin modern bands, extended by $Z_2$ topological insulators reviewed by Hasan and Kane [220]. Baliga's figure of merit ($\varepsilon\mu E_c^3$) [222] drives power electronics toward SiC and GaN, surveyed by Millan et al. [223]. Ultra-wide-bandgap $\beta\text{-}\mathrm{Ga_2O_3}$ suffers severe self-heating from low lattice thermal conductivity [224]. Specific 2024 wafer-scaling reliability metrics from a metadata-mismatched trade review are withheld here pending DOI reconciliation.

Ferroic and magnetic classes advanced rapidly. CMOS-compatible $\mathrm{HfO_2}$ ferroelectricity discovered by Boscke et al. [229] and reviewed by Schroeder et al. [230] (metadata-verified) faces wake-up drift; Yan et al. (2024) suppressed elemental inhomogeneity in HZO films to improve endurance [231]. In magnetism, Smejkal, Sinova, and Jungwirth defined altermagnetism as a third collinear phase combining zero net moment with alternating spin splitting [238]. Krempasky et al. (2024) confirmed Kramers degeneracy lifting in MnTe via photoemission [239]. Jiang et al. (2025) extended this phase to room-temperature metallic $d$-wave $\mathrm{KV_2Se_2O}$ [261] (metadata-verified, not read in full).

Thermal transport and nickelates pair major gains with metrology cautions. First-principles Peierls-Boltzmann thermal conductivity [249] guides ultralow-conductivity SnSe [252] (metadata-verified). Gao et al. (2025) stabilized the $Cmcm$ phase in SnSe, maintaining high $zT$ from $673$ to $923\,\mathrm{K}$ [253]. In nickelates, Sun et al. (2023) observed signatures near $80\,\mathrm{K}$ in pressurized bulk $\mathrm{La_3Ni_2O_7}$ above $14\,\mathrm{GPa}$ [259]. Dong et al. (2024) then mapped oxygen vacancies via ptychography [281]. In 2025, Zhou et al. reported ambient-pressure onset above $40\,\mathrm{K}$ and Meissner signatures in strained epitaxial $\mathrm{(La,Pr)_3Ni_2O_7}$ films [260]. All three nickelate papers remain metadata-verified and unread in full.

Sharp limits bound several frontier claims. Makula, Pacia, and Macyk exposed systematic band-gap errors from misapplying Tauc plots to doped or composite absorbers [244] (metadata-verified). Leykam et al. (2025) noted that topological photonics lacks the disorder robustness of electronic Chern insulators [245] (metadata-verified). For ambient-pressure nickelates [260], thin independent replication and acute oxygen-vacancy sensitivity [281] keep bulk viability open.

Overall confidence across these functional frontiers is moderate. Directly read studies support high confidence for MnTe altermagnetism [239], HZO endurance [231], and SnSe [253]. Confidence drops to moderate because key nickelate records [259], [260], [281] and $\mathrm{KV_2Se_2O}$ [261] are metadata-verified unread items awaiting independent replication. Failure of other laboratories to reproduce zero resistance and diamagnetic Meissner signals above $40\,\mathrm{K}$ in strained, stoichiometry-verified $\mathrm{(La,Pr)_3Ni_2O_7}$ would falsify the claim. Retracted room-temperature superconductivity claims are audited separately with imaging artifacts.


## 5. Characterization Metrology, Engineering Material Classes, and Energy Materials

Modern materials discovery depends on measuring atomic structure, interfacial chemistry, and buried defects without introducing measurement artifacts that mimic new physics. Across structural classes and energy devices, high-resolution microscopy and operando tomography expose mechanisms invisible to bulk averages, yet uncalibrated spectroscopy, beam damage, and overfitting remain frequent sources of false claims.

### 5.1 Atomic-Scale Ptychography, Operando XCT, and Metrology Failure Modes

Classical diffraction tools anchor phase identification and microstructure analysis, but each tool compresses spatial information differently. The Scherrer relation [264] estimates coherent crystallite size from peak broadening, while Rietveld refinement software such as GSAS-II [267] fits full powder profiles to extract lattice parameters and phase fractions. Because average Bragg reflections erase local non-periodic distortions, total-scattering pair distribution function workflows such as PDFgetX3 [268] recover short-range bond-length distributions. Orientation mapping toolboxes like MTEX [271], four-dimensional scanning transmission electron microscopy packages such as py4DSTEM [278], and spectroscopic platforms like HyperSpy [279] standardize reproducible data reduction across microscopy workflows.

Multislice electron ptychography advances spatial resolution past conventional aberration-corrected scanning transmission electron microscopy by inverting full diffraction patterns into dose-efficient phase maps. Chen et al. (2021) resolved atoms in $\text{PrScO}_3$ down to a documented thermal-vibration blur limit near $0.23\,\text{\AA}$ in full-text *Science* evidence [280]. Gladyshev et al. (2026) extended this phase-retrieval framework to image spatially correlated lattice vibrations at room temperature [283]. Metadata-verified records report two further frontiers that remain unread in full here: energy-filtered imaging of oxygen vacancies and ligand holes in $\text{La}_3\text{Ni}_2\text{O}_{7-\delta}$ [281], and low-dose imaging near $2\,\text{\AA}$ at roughly $100\,\text{e}^-/\text{\AA}^2$ in beam-sensitive metal-organic frameworks [282].

Phase-retrieval microscopy reduces electron dose, yet it cannot remove physical limits on specimen stability or interpretation. Thermal atomic vibrations impose an intrinsic blur near $0.23\,\text{\AA}$ even in radiation-hard oxides [280]. Egerton (2019) quantified how knock-on displacement, radiolysis, charging, and beam heating still degrade organic, halide, and hydrated specimens during transmission electron microscopy unless cryo-cooling and strict dose budgets are enforced [506]. Similarly, synchrotron X-ray computed tomography enables operando tracking of buried voids and cracks inside opaque solid-state battery cells, though cell-level electrochemical fracture mechanics belong to Subsection 5.3 rather than general metrology.

Chemical-state spectroscopy suffers from systematic referencing errors that persist across decades of published papers. Although the NIST XPS Database (SRD 20) supplies evaluated reference binding energies [289], analysts routinely anchor insulating spectra to an assumed adventitious carbon C 1s peak at $284.8\,\text{eV}$. Greczynski and Hultman demonstrated in a read *Angewandte Chemie* critique [504] that work-function differences and substrate coupling shift adventitious C 1s by more than $1$ to $2\,\text{eV}$. Metadata-verified methodological reviews by the same two authors reinforce this systematic error [503], [505]. An independent consensus guide by Baer et al. (2020) confirms that uncalibrated charge neutralization distorts oxidation-state assignments [290]. Historical tables tied to unverified C 1s shifts remain difficult to audit retroactively because raw work-function metadata were rarely archived.

Overfitting and impurity artifacts compound these calibration gaps. Toby (2006) warned in a metadata-verified assessment that low Rietveld weighted profile factors ($R_{\text{wp}}$) do not guarantee a correct crystal structure because background noise, parameter correlations, and poor counting statistics artificially deflate fit residuals [507]. High-profile superconductivity episodes illustrate what breaks when metrology omits single-crystal and phase-purity controls. Independent studies traced purported LK-99 anomalies to $\text{Cu}_2\text{S}$ phase transitions [508], ferromagnetic impurities [510], and insulating diamagnetic single crystals [509], with a news synthesis summarizing the debunking [512]. Official *Nature* retraction notes for carbonaceous sulfur hydride [513] and lutetium-nitrogen hydride [514] stand as strong failure evidence against unverified transport claims.

Confidence in these metrology findings is high because full-text primary ptychography studies [280], [283], independent XPS calibration critiques [290], [504], and direct experimental refutations and retractions [509], [513], [514] converge across separate origin clusters. Readers should still note that the nickelate vacancy paper [281], the low-dose framework study [282], and the Rietveld critique [507] rely on verified metadata records rather than full-text extraction. A concrete falsifier for the XPS referencing critique would be a blinded inter-laboratory round-robin showing less than $0.1\,\text{eV}$ C 1s binding-energy variance across diverse insulating oxides and carbides without explicit work-function referencing.

### 5.2 Structural Alloys, High-Entropy Systems, Ceramics, Polymers, and Composites

Multi-principal-element alloys tested a bold thermodynamic claim: that equiatomic mixing of five or more elements maximizes configurational entropy and locks alloys into single-phase solid solutions. Yeh et al. (2004) articulated this high-entropy hypothesis [314]. The ideal mixing entropy scales logarithmically with the number of equiatomic species $N$:

$$
\Delta S_{\text{mix}} = -R \sum_{i=1}^{N} x_i \ln x_i = R \ln N
$$

where $R = 8.314\,\text{J}/(\text{mol}\cdot\text{K})$ is the gas constant and $x_i$ is the mole fraction of component $i$. For $N = 5$, $\Delta S_{\text{mix}} = 1.61R$ ($13.4\,\text{J}/(\text{mol}\cdot\text{K})$). Yet non-ideal mixing enthalpies of competing intermetallics and atomic-size mismatches routinely overwhelm $T\Delta S_{\text{mix}}$ below very high temperatures.

Empirical audits refute pure configurational-entropy stabilization as a universal design rule. A metadata-verified review by Miracle and Senkov (2017) surveyed more than 400 multi-principal-element alloys and reported that most form multiphase microstructures rather than single-phase solid solutions [315]. Independent thermodynamic critiques by Otto et al. (2013) [500] and Pickering and Jones (2016) [501], also verified at metadata level, show that mixing enthalpy and competing intermetallic formation govern phase stability across most compositions. Even single-phase alloys exhibit ubiquitous chemical short-range order tied to thermal history, as documented by Han et al. (2024) [83], violating the ideal random-solution premise.

Rejecting the naive entropy slogan does not diminish chemically complex alloys as a structural design space. Cook et al. (2024) demonstrated in read *Science* evidence that the refractory medium-entropy alloy NbTaTiHf develops exceptional fracture toughness through dynamic kink-band plasticity across cryogenic and elevated temperatures [318]. Likewise, periodic spinodal decomposition creates double-strengthened medium-entropy microstructures that decouple strength from brittle localization [168]. Complex composition spaces deliver engineering gains when researchers engineer deformation mechanisms directly rather than relying on mixing entropy alone.

Other structural classes balance monolithic limits against processing and architecture. In ceramics, self-catalytic flash sintering (2026 metadata record) applies electric fields to densify powders rapidly at lower furnace temperatures [324], yet uneven Joule heating risks thermal runaway and grain-size heterogeneity at part scale. For polymer-matrix composites, the Halpin-Tsai equations reviewed by Halpin Affdl and Kardos (1976) [332] interpolate stiffness from fiber aspect ratio and matrix modulus. Engineers can therefore tailor directional stiffness and damage tolerance beyond monolithic metals.

Structural steel remains the dominant volume alloy and therefore anchors industrial sustainability efforts. Raabe (2023) documented in *Chemical Reviews* the global energy and emissions footprint of primary metals [394], while Raabe et al. (2024) mapped thermodynamic and microstructural strategies for upcycling heterogeneous scrap into sheet steel [308]. Complementing scrap recycling, hydrogen direct reduction assessed by Vogl et al. (2018) replaces carbon reductants in primary ironmaking [392]. Quantitative Ashby beam-and-panel selection indices and the global scrap mass balance are evaluated directly in Section 06.

Confidence in the multi-principal-element phase-stability conclusion is high because the survey of more than 400 alloys [315] aligns with independent enthalpy critiques [500], [501], short-range-order measurements [83], and the 2024 NbTaTiHf fracture study [318]. A subtle limitation is that the Miracle and Senkov survey [315] and the flash-sintering study [324] were verified via metadata records rather than full text. This conclusion would be falsified by an unbiased random survey of more than 200 equiatomic five-element alloys showing over 80 percent single-phase solid solutions down to half their melting temperature.

### 5.3 Energy Materials: All-Solid-State Batteries (ACH 2B-5) and Perovskite Photovoltaics

Replacing flammable liquid organic electrolytes with ceramic or sulfide solid electrolytes promised safe lithium-metal anodes with higher cell energy density, as outlined by Janek and Zeier (2016) [343] and reviewed via atomistic and machine-learning modeling in 2025 [346]. Yet classical continuum elasticity led many researchers to expect that any solid electrolyte with a high shear modulus would mechanically block lithium dendrites. That expectation breaks down when real manufacturing defects enter the interface.

Three coupled failure mechanisms refute near-term drop-in parity between lithium-metal all-solid-state batteries (ASSBs) and liquid lithium-ion cells across mainstream electric-vehicle markets in 2025 to 2026. First, Porz et al. (2017) showed (metadata-verified) that lithium penetrates rigid ceramic electrolytes through pre-existing surface flaws [490]. Operando X-ray computed tomography by Ning et al. (2021) [491] and Ning et al. (2023) [492] confirmed in full-text reads that dendrite initiation cracks subsurface flaws and propagation proceeds via wedge-opening chemo-mechanical fracture at practical current densities. Second, Kasemchainan et al. (2019) proved that lithium stripping creates interfacial voids whenever extraction outpaces lithium creep replenishment [493]. During subsequent plating, those voids concentrate current into local hotspots and trigger filament growth.

Third, stack pressure creates an opposing operating trap. Low pressure lets stripping voids grow rapidly above the critical stripping current [493]. Conversely, Doux et al. (2020) documented (metadata-verified) that 25 to 75 MPa stack pressure in sulfide test cells extrudes soft lithium through cracks and shorts the cell [496]. Broader reviews of the lithium-metal anode [494] confirm these interfacial limits. Industrial critiques by Janek and Zeier (2023) [344] and Albertus et al. (2021) [495] further show that sulfide $\text{H}_2\text{S}$ toxicity, dry-room costs, and pack overheads keep economics behind lithium-ion cells.

| Evidence Item (Origin Cluster) | WoE | H1: Near-Term EV Parity | H2: Coupled Barriers | H3: Niche / Halide Bridge |
| :--- | :--- | :--- | :--- | :--- |
| Porz 2017 flaw-driven Li penetration [490] | Medium (metadata) | Refutes | Strongly consistent | Consistent |
| Ning 2021 and 2023 operando XCT cracking [491], [492] | High | Refutes | Strongly consistent | Neutral |
| Kasemchainan 2019 critical stripping voiding [493] | High | Refutes | Strongly consistent | Neutral |
| Doux 2020 stack pressure 25 to 75 MPa trap [496] | Medium (metadata) | Refutes | Strongly consistent | Consistent |
| Janek and Zeier 2023 [344] and Albertus 2021 [495] cost/scale | Medium (metadata) | Refutes | Strongly consistent | Strongly consistent |
| Fu 2025 halide ASSB [345] and Ko 2025 interlayer [302] | Medium | Consistent | Inconsistent | Strongly consistent |

In this Analysis of Competing Hypotheses comparison, broad 2025 to 2026 parity (H1) is refuted by five independent high-weight lines of evidence. Coupled physical and manufacturing barriers (H2) jointly prevail with a niche-first bridge (H3). All-in-one halide electrolytes reported by Fu et al. (2025) [345] and metal-interlayer anode-less cells [302] mitigate interfacial degradation and sulfide $\text{H}_2\text{S}$ hazards. Both rely on metadata-verified studies and still lack gigawatt-scale cost curves.

A computed engineering walkthrough illustrates why laboratory stack pressures of 25 to 75 MPa erode pack-level specific energy. Assume an illustrative $100\,\text{cm}^2$ ($0.01\,\text{m}^2$) square pouch footprint ($L = 0.10\,\text{m}$) clamped by high-strength steel tie-rods and two simply supported square steel endplates ($\sigma_{\text{allow}} = 500\,\text{MPa}$, steel density $\rho = 7.85\,\text{Mg/m}^3$, rod span $0.05\,\text{m}$). These values are textbook reference inputs for a computed hardware check, not measured packs. Axial clamping force equals $F = P \cdot A$. Maximum bending stress in a simply supported square plate scales as $\sigma_{\max} \approx 0.2874 P L^2 / t^2$, giving endplate thickness $t = \sqrt{0.2874 P L^2 / \sigma_{\text{allow}}}$.

| Stack Pressure $P$ (MPa) | Regime Basis | Clamping Force $F$ (kN) | Tie-Rod Area ($\text{cm}^2$) | Endplate Thickness $t$ (mm) | Two Endplates + Rods Mass (kg) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1.0 | Low-pressure target (voiding risk [493]) | 10.0 | 0.20 | 2.40 | 0.38 |
| 5.0 | Intermediate reference window | 50.0 | 1.00 | 5.36 | 0.88 |
| 25.0 | Lower sulfide test regime [496] | 250.0 | 5.00 | 11.99 | 2.08 |
| 75.0 | Upper sulfide test regime [496] | 750.0 | 15.00 | 20.76 | 3.85 |

The computed mass penalty climbs from $0.38\,\text{kg}$ at $1\,\text{MPa}$ to $3.85\,\text{kg}$ at $75\,\text{MPa}$ for a single $100\,\text{cm}^2$ clamping face, even before bolts, springs, or thermal pads are counted. Stacking multiple pouches in series shares the two endplates across the stack while tie-rod length grows with stack thickness, so reducing required pressure toward or below $1\,\text{MPa}$ directly dictates whether cell-level gains survive module integration [344], [495].

Halide perovskite photovoltaics confront a distinct laboratory-to-field gap. Single-junction conversion efficiency obeys the Shockley-Queisser detailed-balance ceiling near 33.7 percent under AM1.5G illumination [347]. Monolithic perovskite-on-silicon tandems push past that single-junction limit, and Jia et al. (2025) reported in a metadata-verified *Nature* study that asymmetric self-assembled monolayers improve charge extraction and stability [349]. However, Boyd et al. (2019) cataloged moisture, thermal, ultraviolet, and mobile-ion degradation channels in read *Chemical Reviews* evidence [498]. Zhang et al. (2025) showed in a three-year read study that indoor ultraviolet tests diverge from outdoor module ageing [499]. Community ISOS protocols [497] standardize lab testing, yet indoor hero-cell efficiency remains decoupled from multi-year outdoor IEC certification.

Overall confidence in the solid-state battery synthesis is moderate, balancing high-confidence failure physics against early commercial uncertainty. Operando XCT cracking [491], [492] and critical stripping current [493] were read directly, though they share Oxford research-group lineage, while economic critiques [344], [495], stack-pressure data [496], and halide advances [345] rely on metadata records. The solid-state battery parity conclusion would be falsified by a third-party-verified ampere-hour-scale lithium-metal pouch achieving over $350\,\text{Wh/kg}$, more than 1,000 cycles, and at least 3 C charging at $1\,\text{MPa}$ or less stack pressure and competitive USD/kWh cost.


## 6. Processing, Additive Manufacturing, Sustainability, and ICME

Material chemistry sets theoretical property ceilings, but processing routes decide the defect populations, residual stresses, and carbon footprints of real engineering parts. Metal additive manufacturing illustrates how rapid solidification creates novel microstructural freedom alongside stochastic flaw tails that block uninspected aerospace deployment. At the fleet and plant scale, performance-index selection and global scrap mass balances bound how quickly structural metals can decarbonize.

### 6.1 Solidification, Sintering, Metal AM Physics, and Qualification Limits (ACH 2B-4)

Laser powder bed fusion (LPBF) and directed energy deposition (DED) melt localized powder volumes under steep thermal gradients and cooling rates exceeding conventional casting by orders of magnitude. Foundational reviews by Frazier (2014) [380] and DebRoy et al. (2018) [382] map how laser power, scan speed, and hatch spacing control melt-pool geometry, solidification texture, and process-structure-property links. Mesoscopic multiphysics modeling reveals how recoil pressure, Marangoni convection, spatter, and powder denudation govern defect nucleation inside each track [483].

Four physical failure mechanisms block as-built metal additive manufacturing from serving as a drop-in wrought equivalent for fracture-critical aerospace parts. First, commercial high-strength wrought aluminum alloys such as Al-7075 and Al-6061 possess wide freezing ranges that trap brittle interdendritic liquid films during rapid solidification. Martin et al. (2017) showed (metadata-verified) that these alloys catastrophically hot-crack under LPBF unless tailored nucleant nanoparticles trigger equiaxed solidification [479]. Second, ultrahigh-speed synchrotron X-ray imaging read directly in *Science* explains stochastic subsurface porosity. Cunningham et al. (2019) resolved the sharp transition from conduction melting to deep vapor-depression keyholing [480], and Zhao et al. (2020) proved that moving keyhole-tip instabilities pinch off inert gas bubbles inside Ti-6Al-4V [481].

Third, extreme thermal cycling locks residual tensile stresses approaching the material yield strength into as-built components, as reviewed via metadata by Bartlett and Li (2019) [485], while directional heat extraction creates columnar grains and anisotropic mechanical properties [488]. Fourth, high-cycle fatigue life responds to the largest extreme-value flaw rather than average bulk density. Reviews by Sanaei and Fatemi (2021) [482] and Yadollahi and Shamsaei (2017) [484] link sharp lack-of-fusion clusters and edge pores to severe fatigue scatter. X-ray tomography assessments by du Plessis et al. (2020) confirm that these extreme-value flaws dominate life even above 99.5 percent bulk density [487]. Aerospace reviews by Gorelik (2017) [486] and Seifi et al. (2016) [489] note that inspection limits and missing wrought-equivalent allowables block direct certification. Quantitative Paris-law crack-growth integration for keyhole pores appears in Section 04.

| Evidence Item (Origin Cluster) | WoE | H1: Drop-In Wrought | H2: Defect-Tail / Qualified | H3: Non-Critical Only |
| :--- | :--- | :--- | :--- | :--- |
| Martin 2017 Al-7075/6061 hot cracking [479] | Medium (metadata) | Refutes | Strongly consistent | Consistent |
| Cunningham 2019 and Zhao 2020 keyhole X-ray [480], [481] | High | Refutes | Strongly consistent | Neutral |
| Sanaei and Fatemi [482] and du Plessis [487] defect-tail HCF | Medium (metadata) | Refutes | Strongly consistent | Consistent |
| Bartlett and Li [485] residual stress and anisotropy [488] | Medium (metadata) | Inconsistent | Strongly consistent | Neutral |
| Gorelik [486] and Seifi [489] aerospace qualification gaps | High | Refutes | Strongly consistent | Consistent |
| Qu 2024 near-void-free LPBF Ti-6Al-4V near 1 GPa [205] | Medium (metadata) | Neutral | Strongly consistent | Refutes |

Evaluating these competing hypotheses refutes both extreme positions. Drop-in wrought equivalence for as-built, uninspected parts (H1) is refuted by hot cracking, keyhole gas trapping, yield-scale residual stress, and extreme-value fatigue scatter. Conversely, treating metal AM as capped to non-critical brackets (H3) is directly refuted by Qu et al. (2024) [205]. Their metadata-verified *Nature* study reports near-void-free LPBF Ti-6Al-4V coupons reaching roughly $1\,\text{GPa}$ fatigue resistance, surpassing wrought Ti-6Al-4V [205]. Conditional qualification (H2) prevails. Closing the gap to thick, complex aerospace hardware requires narrow process windows, adaptive in-situ powder-bed monitoring reviewed in 2025 [385], hot isostatic pressing, surface finishing, and statistical XCT defect-tail auditing.

Confidence in this additive manufacturing verdict is high. Direct synchrotron X-ray imaging of keyhole physics [480], [481] and closed-loop monitoring reviews [385] align with independent fatigue, residual-stress, XCT, and certification syntheses [482], [485], [486], [487], [489]. Because several reviews [382], [479], [482], [485], [487] and the 2024 Ti-6Al-4V study [205] rely on metadata records, verify part-specific pore-detection thresholds against NASA or FAA standards before certification. The verdict would be falsified by multi-build datasets showing as-built parts above 99.5 percent density with uninspected edge defects matching wrought high-cycle fatigue lower bounds.

### 6.2 Ashby Material Selection, ICME Workflows, and Structural Metal Decarbonization

Translating materials physics into component design requires linking hierarchical processing-structure-property-performance (PSPP) models to quantitative selection criteria. Olson (1997) formalized this systems-design chain in *Science* [418], and the U.S. National Research Council scaled it into Integrated Computational Materials Engineering (ICME) guidelines for industrial alloy qualification [419]. Open-source multiphysics platforms such as DAMASK couple crystal plasticity, thermal evolution, and damage modeling from single-crystal grains up to component meshes [420]. At the candidate-screening stage, Ashby material performance indices convert geometric constraints such as stiffness and minimum mass into algebraic rankings across material families [390].

A computed comparison illustrates how loading geometry reshapes material ranking. The textbook reference inputs below are used for computed screening, not new experiments: structural steel ($E = 210\,\text{GPa}$, $\rho = 7.85\,\text{Mg/m}^3$), Al-7075 ($E = 71.7\,\text{GPa}$, $\rho = 2.81\,\text{Mg/m}^3$), and Ti-6Al-4V ($E = 114\,\text{GPa}$, $\rho = 4.43\,\text{Mg/m}^3$). Quasi-isotropic carbon-fiber reinforced polymer (CFRP) uses $E = 70\,\text{GPa}$ and $\rho = 1.55\,\text{Mg/m}^3$. Maximizing stiffness-to-mass requires maximizing $M_1 = E^{1/2}/\rho$ for a stiff beam in bending and $M_2 = E^{1/3}/\rho$ for a flat plate in bending [390]:

| Reference Material | $E$ (GPa) | $\rho$ ($\text{Mg/m}^3$) | Beam Index $M_1 = E^{1/2}/\rho$ | Panel Index $M_2 = E^{1/3}/\rho$ |
| :--- | :--- | :--- | :--- | :--- |
| Structural steel | 210.0 | 7.85 | 1.85 | 0.76 |
| Ti-6Al-4V | 114.0 | 4.43 | 2.41 | 1.09 |
| Al-7075 | 71.7 | 2.81 | 3.01 | 1.48 |
| Quasi-isotropic CFRP | 70.0 | 1.55 | 5.40 | 2.66 |

Units are $\text{GPa}^{1/2}/(\text{Mg/m}^3)$ for $M_1$ and $\text{GPa}^{1/3}/(\text{Mg/m}^3)$ for $M_2$. Quasi-isotropic CFRP leads both indices by a wide margin, while Al-7075 edges Ti-6Al-4V on pure bending stiffness-to-mass before temperature, fatigue, or galvanic-corrosion constraints enter the design. Structural steel lags sharply on the panel index $M_2$ (less than one-third of CFRP), yet dominates global structural tonnage because pure mass-efficiency indices ignore embodied manufacturing energy, feedstock cost, joining reliability, and end-of-life recyclability.

Those fleet-scale constraints expose hard thermodynamic limits on decarbonizing structural metals. In documented *Chemical Reviews* accounting, Raabe (2023) reports that metals drive roughly 40 percent of industrial greenhouse-gas emissions and roughly 10 percent of global energy consumption, while post-consumer scrap supplies only about one-third of current annual demand [394]. Closing the remaining two-thirds primary-metal gap cannot rely on recycling alone. Decarbonizing primary ironmaking requires hydrogen direct reduction (H2-DRI), assessed by Vogl et al. (2018) [392]. In parallel, circular sheet-steel metallurgy must absorb heterogeneous scrap containing copper and tin without embrittlement, as synthesized by Raabe et al. (2024) [308].

Confidence in these selection and decarbonization conclusions is moderate. Ashby algebraic indices and global mass-balance ratios are mathematically exact, and the underlying primary reviews [308], [392], [394], [418] were read directly. However, Raabe leads both sustainability syntheses [308], [394] (shared Max-Planck-Institut lineage), and real H2-DRI deployment speed depends on renewable-electricity prices, electrolyzer capital costs, and carbon-pricing policies outside materials science proper [392]. This mass-balance ceiling would be falsified if global steel scrap supply exceeded 70 percent of annual demand before 2040 without a sharp contraction in global infrastructure growth.


## 7. Computational Materials Science, AI Discovery, and Disconfirming Limits

### 7.1 Electronic-Structure Verification and XC Functional Error Hierarchy (ACH 2B-3)

Modern density functional theory (DFT) codes agree closely whenever they solve the same exchange-correlation (XC) functional. VASP [399], Quantum ESPRESSO [400], and GPAW [406] anchor open databases such as the Materials Project [402], linked with ASE [412] and LAMMPS [413]. Across 15 codes and 71 unaries, the Delta-gauge study by Lejaeghere et al. established sub-meV/atom reproducibility (documented, [464]). Bosoni et al. extended that check across $Z = 1$ to $96$ using 960 all-electron equation-of-state (EOS) curves covering four unaries and six cubic oxides per element [465]. Their automated `AiiDA` workflows cross-checked `WIEN2k` against `FLEUR` using $\Delta$, $\epsilon$, and $\nu$ error metrics to expose pseudopotential discrepancies [465]. Sub-meV/atom agreement refutes solver variance as the primary source of DFT error.

Approximations inside the XC functional dominate 0 K prediction error by over an order of magnitude. Cohen, Mori-Sanchez, and Yang traced these limits to delocalization (self-interaction) error and static correlation error (documented, [454]), extending Perdew and Zunger's correction [455]. Semilocal generalized gradient approximations (GGA) over-delocalize $d$ electrons and misplace $\text{O}_2$ binding energies in transition-metal oxides (documented, [456]). Mixing GGA metals with GGA+$U$ oxides shifts reaction diagrams systematically. Jain et al. showed that compatibility corrections cut ternary-oxide enthalpy error from between 7.7% and 21% to below 2% (documented, [457]).

Residual XC errors still flip marginal phase diagrams after compatibility calibration. Hautier et al. reported roughly 24 meV/atom residual error on ternary-oxide formation energies from binary oxides (documented, [458]). Kirklin et al. found matching calorimetry biases across the Open Quantum Materials Database [459]. Meta-GGAs such as SCAN [404], [460] improve geometries and enthalpies over PBE, yet overestimate itinerant magnetic moments and require dense integration grids. Stabilized $\text{r}^2\text{SCAN}$ restores numerical efficiency while retaining correlated transition-metal oxide errors [405], [461]. Because semilocal functionals omit the derivative discontinuity, Borlido et al. confirmed severe band-gap underestimation against HSE06 and $GW$ [462]. Medvedev et al. tested 128 functionals and showed empirical post-2000 fitting lowered energy error while degrading electron densities [463].

Finite-temperature physics adds a mandatory secondary term near synthesis or melting. Grabowski et al. showed in aluminum that explicit vibrational anharmonicity and thermal vacancies shift free energies below melting, missing from static 0 K hulls (documented, [466]). Numerical code variance is refuted, XC error governs 0 K accuracy, and missing anharmonicity enters additively at high temperature.

Legacy databases mixing incompatible pseudopotentials, $k$-point meshes, or uncalibrated GGA+$U$ shifts [457] can still inject tens of meV/atom offsets. Confidence in this synthesis is high because 960 all-electron EOS curves [465] cleanly isolate sub-meV/atom solver precision from roughly 24 meV/atom oxide error [458] and 128-functional density drift [463]. One caveat is that [454] to [456], [458] to [462], [464], and [466] were metadata-verified without full-text reading. A multi-code check exceeding 5 meV/atom EOS discrepancy on $Z = 1$ to $96$ PBE curves would falsify it.

### 7.2 Universal ML Interatomic Potentials: Softening, Non-Conservation, and High-Pressure Limits (ACH 2B-2)

Universal machine-learning interatomic potentials (uMLIPs) approximate DFT forces at linear scaling across elements. Early models progressed from M3GNet [425] and charge-informed CHGNet [426] to higher-order equivariant MACE [424], MACE-MP-0 [428], multi-GPU SevenNet [430], and active-learned MatterSim [429]. Meta FAIR scaled EquiformerV2 [427] onto over 110 million non-equilibrium OMat24 frames [431], built smooth conservative eSEN [433], and trained UMA on roughly 500 million structures [434]. Orb targeted speed, running 3 to 6 times faster and lowering Matbench Discovery error by 31% at release (documented, [432]). Matbench Discovery [435] standardized static hull rankings, yet static scores hide dynamic failure.

Independent audits refute zero-shot drop-in replacement of DFT. Deng et al. tested M3GNet, CHGNet, and MACE-MP-0 and found systematic potential-energy-surface (PES) softening on out-of-distribution (OOD) surfaces, defects, barriers, and phonons (documented, [467]). Training mainly on ambient `MPtrj` relaxations undersamples strained bonds and flattens curvature. Fu et al. (MDsim) [468] and Stocker et al. [473] showed that low static force RMSE fails to prevent bond explosions in hot molecular dynamics (MD). Bigi, Langer, and Ceriotti proved that non-conservative direct-force models like Orb [432] violate curl-free forces ($\nabla \times \mathbf{F} \neq \mathbf{0}$), breaking energy conservation and Boltzmann sampling (documented, [469]).

Property benchmarks reveal sharp OOD blind spots. Focassio et al. exposed persistent surface-energy and under-coordinated relaxation errors [471]. Berger, Bagheri, and Komsa mapped failure regimes across point-defect screening [478]. EGraFFBench [475] and NIST CHIPS-FF [476] confirmed gaps across elastic tensors, phonons, defects, and surfaces, echoing earlier validation guides [472], [474]. From 0 to 150 GPa, Loew et al. documented severe EOS and stability collapse caused by ambient-pressure training bias (documented, [477]).

An illustrative computed walkthrough propagates PES softening into vibrational free energy. For a harmonic mode of mass $m$ and true spring constant $k$, $\omega_0 = \sqrt{k / m}$. Softening curvature by $\Delta k / k$ shifts frequency by:

$$
\frac{\Delta \omega}{\omega_0} = \sqrt{1 + \frac{\Delta k}{k}} - 1
$$

Grounded qualitatively in Deng et al. [467] (computed scenarios, not experimental measurements), $-10\%$ softening shifts $\omega$ by $-5.1\%$, and $-25\%$ softening shifts $\omega$ by $-13.4\%$. In the classical limit ($3$ modes per atom), the vibrational free-energy bias is:

$$
\Delta F_{\text{vib}} = 3 k_B T \ln\!\left(\frac{\omega_{\text{soft}}}{\omega_0}\right)
$$

At $300\ \text{K}$, $-10\%$ softening introduces $-4.1\ \text{meV/atom}$ and $-25\%$ softening introduces $-11.2\ \text{meV/atom}$ of artificial free-energy stabilization (computed). At $1000\ \text{K}$, those biases grow to $-13.6\ \text{meV/atom}$ and $-37.2\ \text{meV/atom}$ (computed). That spurious free-energy shift rivals or exceeds the 24 meV/atom ternary-oxide DFT error [458]. It distorts polymorph competition and marginal dynamical stability before non-conservative drift [469] even enters.

Claims restricting uMLIPs strictly to bulk relaxations are likewise refuted. On roughly 10,000 harmonic phonon benchmarks, Loew et al. showed select conservative models achieve strong accuracy [470]. Deng et al. also showed few-shot fine-tuning recovers softened curvatures [467]. Conservative smooth-PES models trained on non-equilibrium data work well after calibration, whereas zero-shot OOD or direct-force MD remains unreliable.

Confidence is high because eight independent suites, including NIST CHIPS-FF [476] and ICML 2025 [469], converge on these exact limits. Meta FAIR spans [427], [431], [433], and [434], reducing independence inside their scaling curves, while [472] to [474] remain metadata-verified. A zero-shot `MPtrj`-only model matching DFT phonons and 150 GPa EOS within 5% MAE would falsify these limits. So would a non-conservative MLIP preserving NVE statistics over 10 ns reactive MD without thermostats.

### 7.3 AI Crystal Generation, Autonomous Synthesis Audits, Dark Reactions, and KAC Signposts (ACH 2B-1)

Generative crystal models evolved from CDVAE [436] and DiffCSP [437] to GNoME [438], FlowMM [439], CrystaLLM [440], and MatterGen [441]. GNoME screened 2.2 million 0 K DFT hull-stable structures [438]. For experiments, Tom et al. defined self-driving laboratory (SDL) Autonomy Levels 1 to 5 and flagged hardware, drift, clogging, and safety limits [445].

Independent audits overturn claims of autonomous discovery of brand-new materials. Cheetham and Seshadri questioned GNoME's novelty, credibility, and utility, noting default `StructureMatcher` deduplication flaws and missing kinetics (documented, [447]). In 2026, Juelsholt showed MatterGen still omits substitutional disorder and regenerates training-set compounds [449]. Sun et al. [450] and Aykol et al. [451] demonstrated that metastability bounds vary with chemistry and amorphous competitors. Bartel et al. tested 85,014 Materials Project compositions and proved hull decomposition errors compound even at low energy RMSE [452]. Partially supervised learning cannot treat unsynthesized structures as true negatives (documented, [453]).

A dated 2023 to 2026 audit tracks all 43 attempted A-Lab products. In December 2023, Szymanski et al. reported 41 "novel" compounds across 58 targets in 17 days [444]. In March 2024, Leeman et al. re-evaluated all 43 claimed crystal products published across those 41 reported targets (documented, [446]). Roughly two-thirds (about 66.7%) were likely known disordered solid solutions misassigned by automated PXRD, with zero unequivocal brand-new structure types [446]. In January 2026, an official *Nature* Author Correction (*Nature* 650, E1) removed "novel" from the title [448]. It clarified "novel to platform" and revised confirmed realizations from 41 to 36, with 4 inconclusive (documented, [448]).

Positive-only literature biases compound these errors. Raccuglia et al. proved failed hydrothermal "dark reactions" improve synthesis ML over published successes alone [515]. Jia et al. showed anthropogenic reagent bias skews exploratory sampling [516]. Sholl reiterated Agrawal et al.'s (2020) finding that 89% of 130 sampled MOFs lack independent replicate synthesis (documented, [511]).

A-Lab still completed 36 confirmed solid-state syntheses in 17 days using DFT priors [444], [448]. Autonomous novelty discovery is refuted, while human-in-the-loop screening and robotic throughput prevail under disorder-aware checks and negative-data logs. Confidence is high for A-Lab and MatterGen because three read audits [446], [447], [449] align with the 2026 correction [448]. Confidence is moderate when generalizing MOF replication rates [511] to alloys and ceramics. Blinded SDL runs hitting at least 50% confirmed, disorder-audited brand-new structures with negative-data logs would falsify this verdict.

The table summarizes the Key Assumptions Check (KAC) and concrete falsifiers across the report.

| ID | Assumption | Basis | Falsifier / Signpost |
| :--- | :--- | :--- | :--- |
| A1 | Ordered cells proxy crystal stability | [402], [438], [441] | >=50% "novel" outputs collapse to disorder ([446], [449]) |
| A2 | 0 K $E_{\text{hull}}$ filters synthesizability | [402], [450], [451] | Hit rate <20% for $E_{\text{hull}} \le 25\ \text{meV/atom}$ non-oxides |
| A3 | Conservative forces ensure valid MD | [433], [469] | Direct-force MLIP holds NVE >=10 ns reactive MD |
| A4 | DFT codes agree within <1 meV/atom | [464], [465] | >5 meV/atom PBE EOS gap on $Z = 1$ to $96$ |
| A5 | `MPtrj` bias drives softening/EOS error | [467], [477] | `MPtrj`-only model hits <5% phonon and 150 GPa MAE |
| A6 | Defect tails govern AM fatigue life | [481], [482], [487] | Uninspected >99.5% dense AM matches wrought HCF |
| A7 | Fracture/voids/pressure limit ASSBs | [344], [490], [496] | Ah pouch: >350 Wh/kg, >1,000 cycles, >=3 C, <=1 MPa |
| A8 | Dark reactions aid synthesis ML | [511], [515], [516] | Literature-only ML matches failure-informed ML |
| A9 | C 1s = 284.8 eV yields >1 eV error | [290], [503], [504] | Round-robin <0.1 eV C 1s variance unreferenced |
| A10 | Classic laws anchor ML/PINNs | [119], [171], [173] | Black-box ML beats PINNs over 3 decades T/x |

## Suggested PDFs/articles for a possible second research pass

Priority full-text reads cover metadata-verified DFT benchmarks: Lejaeghere et al. (2016) [464], Hautier et al. (2012) [458], and Kirklin et al. (2015) [459]. Borlido et al. (2019) [462] and Grabowski et al. (2009) [466] add band-gap spreads and anharmonic protocols. For metastability, Sun et al. (2016) [450], Aykol et al. (2018) [451], and Jang et al. (2020) [453] merit reading. Prospective benchmarks testing MatterGen [441], FlowMM [439], and CrystaLLM [440] on disordered solid solutions remain open. Third-party audits of MatterSim [429], Orb [432], and UMA [434] on reactive catalysis and multi-nanosecond NVE MD will update uMLIP limits after December 2026.

## Sources

[5] https://global.oup.com/academic/product/physical-properties-of-crystals-9780198511656 - Physical Properties of Crystals: Their Representation by Tensors and Matrices
[6] https://doi.org/10.1093/qjmam/43.1.15 - Eigentensors of linear anisotropic elastic materials
[7] https://doi.org/10.1016/S0045-7825%2800%2900263-2 - Some remarks on the compressed matrix representation of symmetric second-order and fourth-order tensors
[17] https://doi.org/10.1021/ja01379a006 - The Principles Determining the Structure of Complex Ionic Crystals
[18] https://doi.org/10.1103/PhysRev.136.B864 - Inhomogeneous Electron Gas
[19] https://doi.org/10.1103/PhysRev.140.A1133 - Self-Consistent Equations Including Exchange and Correlation Effects
[23] https://doi.org/10.1103/PhysRev.37.405 - Reciprocal Relations in Irreversible Processes. I.
[27] https://doi.org/10.1007/978-3-662-10388-3 - The Non-Linear Field Theories of Mechanics
[28] https://doi.org/10.1016/S0031-8914%2840%2990098-2 - Brownian motion in a field of force and the diffusion model of chemical reactions
[37] https://doi.org/10.1107/97809553602060000114 - International Tables for Crystallography, Volume A: Space-group Symmetry (6th ed.)
[38] https://www.cryst.ehu.es - Bilbao Crystallographic Server (Live Portal)
[39] https://doi.org/10.1524/zkri.2006.221.1.15 - Bilbao Crystallographic Server: I. Databases and crystallographic computing programs
[41] https://doi.org/10.1080/27660400.2024.2384822 - Spglib: a software library for crystal symmetry search
[42] https://github.com/spglib/spglib - spglib GitHub Repository
[43] https://doi.org/10.1016/j.commatsci.2012.10.028 - Python Materials Genomics (pymatgen): A robust, open-source python library for materials analysis
[44] https://github.com/materialsproject/pymatgen - pymatgen GitHub Repository
[47] https://doi.org/10.1103/PhysRevX.14.031037 - Spin Space Groups: Full Classification and Applications
[48] https://doi.org/10.1103/PhysRevX.14.031038 - Enumeration and Representation Theory of Spin Space Groups
[57] https://doi.org/10.1103/RevModPhys.86.253 - First-principles calculations for point defects in solids
[58] https://doi.org/10.1103/PhysRevB.78.235104 - Assessment of correction methods for the band-gap problem and for finite-size effects in supercell defect calculations: Case studies for ZnO and GaAs
[59] https://doi.org/10.1103/PhysRevB.89.195205 - Electrostatics-based finite-size corrections for first-principles point defect calculations
[60] https://doi.org/10.1098/rspa.1934.0106 - The mechanism of plastic deformation of crystals. Part I. Theoretical
[61] https://doi.org/10.1007/BF01341478 - Zur Kristallplastizitaet. I
[62] https://doi.org/10.1007/BF01341481 - Ueber eine Art Gitterstoerung, die einen Kristall plastisch machen koennte
[68] https://doi.org/10.1103/PhysRev.78.275 - Dislocation Models of Crystal Grain Boundaries
[74] https://doi.org/10.1016/j.actamat.2009.04.007 - Survey of computed grain boundary properties in face-centered cubic metals: I. Grain boundary energy
[77] https://doi.org/10.1146/annurev-matsci-081619-114055 - Grain Boundary Complexion Transitions
[78] https://doi.org/10.1126/science.adq4147 - Topological grain boundary segregation transitions
[83] https://doi.org/10.1038/s41467-024-49606-1 - Ubiquitous short-range order in multi-principal element alloys
[85] https://doi.org/10.1038/s41524-024-01303-9 - Machine-learning structural reconstructions for accelerated point defect calculations
[86] https://doi.org/10.1103/h66h-y5k6 - Machine-Learning Prediction of Charged-Defect Formation Energies from Crystal Structures
[88] https://doi.org/10.1107/S1600576725002614 - Individual dislocation identification in dark-field X-ray microscopy
[89] https://doi.org/10.2475/ajs.s3-16.96.441 - On the equilibrium of heterogeneous substances
[93] https://doi.org/10.1021/ja01376a009 - SOLUBILITY. XII. REGULAR SOLUTIONS
[94] https://doi.org/10.1021/ie50458a036 - Algebraic Representation of Thermodynamic Properties and the Classification of Solutions
[95] https://doi.org/10.1016/0022-3697%2881%2990144-X - A regular solution model for phases with several components and sublattices, suitable for computer applications
[96] https://doi.org/10.1016/S0925-8388%2800%2901481-X - The compound energy formalism
[97] https://doi.org/10.1007/s11663-000-0103-2 - The modified quasichemical model I - Binary solutions
[103] https://doi.org/10.1016/0364-5916%2891%2990030-N - SGTE data for pure elements
[106] https://doi.org/10.1016/S0364-5916%2802%2900037-8 - Thermo-Calc & DICTRA, computational tools for materials science
[107] https://doi.org/10.1016/j.calphad.2016.05.002 - FactSage thermochemical software and databases, 2010-2016
[108] https://doi.org/10.1186/s40192-014-0029-1 - OpenCalphad - a free thermodynamic software
[109] https://doi.org/10.5334/jors.140 - pycalphad: CALPHAD-based Computational Thermodynamics in Python
[110] https://doi.org/10.1557/mrc.2019.59 - ESPEI for efficient thermodynamic database development, modification, and uncertainty quantification: application to Cu-Mg
[113] https://doi.org/10.1016/S0364-5916%2802%2980006-2 - The alloy theoretic automated toolkit: A user guide
[115] https://github.com/pycalphad/pycalphad - pycalphad/pycalphad GitHub Repository
[116] https://github.com/PhasesResearchLab/ESPEI - PhasesResearchLab/ESPEI GitHub Repository
[117] https://github.com/sundmanbo/opencalphad - sundmanbo/opencalphad GitHub Repository
[118] https://doi.org/10.1201/9781032692401 - Zentropy: Theory and Fundamentals
[119] https://doi.org/10.1016/j.actamat.2025.120747 - Accelerating CALPHAD-Based Phase Diagram Predictions in Complex Alloys Using Universal Machine Learning Potentials: Opportunities and Challenges
[120] https://doi.org/10.1016/j.actamat.2025.121453 - Analytical Gradient-Based Optimization of CALPHAD Model Parameters
[121] https://arxiv.org/abs/2504.18366 - Amending CALPHAD databases using a neural network for predicting mixing enthalpy of liquids
[122] https://arxiv.org/abs/2504.17027 - Density Functional Theory ToolKit (DFTTK) to Automate First-Principles Thermodynamics via the Quasiharmonic Approximation
[123] https://arxiv.org/abs/2604.17665 - pyzentropy: A Python package implementing recursive entropy for first-principles thermodynamics
[124] https://arxiv.org/abs/2606.01305 - How Can Machine Learning Accelerate CALPHAD Free Energy Modeling?
[125] https://arxiv.org/abs/2608.00516 - Machine-Learning-Compatible CALPHAD-type Optimization from Phase Equilibria by Auto-differentiation
[131] https://doi.org/10.1007/s11661-010-0177-7 - A Commentary on 'Diffusion, Mobility and Their Interrelation through Free Energy in Binary Metallic Systems,' L.S. Darken: Trans. AIME, 1948, vol. 175, p. 184ff
[132] https://doi.org/10.1063/1.1699825 - Calculation of Diffusion Penetration Curves for Surface and Grain Boundary Diffusion
[133] https://doi.org/10.1080/14786441208561131 - CXXXVIII. Concentration contours in grain boundary diffusion
[134] https://doi.org/10.1039/TF9615701191 - Influence of dislocations on diffusion kinetics in solids with particular reference to the alkali halides
[135] https://doi.org/10.1016/S0921-5093%2898%2900978-2 - Grain boundary diffusion: recent progress and future research
[136] https://doi.org/10.1063/1.351745 - Models for numerical treatment of multicomponent diffusion in simple phases
[137] https://doi.org/10.1361/105497100770340057 - DICTRA, a tool for simulation of diffusional transformations in alloys
[138] https://doi.org/10.1515/zpch-1926-11927 - Keimbildung in übersättigten Gebilden
[139] https://doi.org/10.1002/andp.19354160806 - Kinetische Behandlung der Keimbildung in übersättigten Dämpfen
[144] https://doi.org/10.1126/science.aaa6760 - Crystallization by particle attachment in synthetic, biogenic, and geologic environments
[162] https://doi.org/10.1063/1.1744102 - Free Energy of a Nonuniform System. I. Interfacial Free Energy
[163] https://doi.org/10.1016/0001-6160%2861%2990182-1 - On spinodal decomposition
[164] https://doi.org/10.1016/0022-3697%2861%2990054-3 - The kinetics of precipitation from supersaturated solid solutions
[165] https://doi.org/10.1002/bbpc.19610650704 - Theorie der Alterung von Niederschlägen durch Umlösen (Ostwald-Reifung)
[167] https://doi.org/10.1146/annurev.matsci.32.112001.132041 - Phase-Field Models for Microstructure Evolution
[168] https://doi.org/10.1038/s41467-024-50078-6 - Periodic spinodal decomposition in double-strengthened medium-entropy alloy
[170] https://doi.org/10.1063/5.0222001 - Elemental diffusion coefficient prediction in conventional alloys using machine learning
[171] https://doi.org/10.1016/j.actamat.2025.121649 - Extracting composition-dependent diffusion coefficients over a very large composition range in NiCoFeCrMn high entropy alloy following strategic design of diffusion couples and physics informed neural network numerical method
[172] https://doi.org/10.1103/n3b1-tgjv - Nonclassical Nucleation Pathways in Liquid Condensation Revealed by Simulation and Theory
[173] https://arxiv.org/abs/2603.09693 - Physics-informed neural operator for parametric phase-field modelling of interfacial degradation and microstructural evolution
[174] https://doi.org/10.1038/s41524-026-02381-7 - Defect-aware graph learning of unified vacancy thermodynamics and kinetics in Nb-Mo-Ta refractory alloys
[175] https://doi.org/10.1088/0370-1298/65/5/307 - The Elastic Behaviour of a Crystalline Aggregate
[176] https://doi.org/10.1103/PhysRevLett.101.055504 - Universal Elastic Anisotropy Index
[177] https://doi.org/10.1103/PhysRevB.90.224104 - Necessary and sufficient elastic stability conditions in various crystal systems
[178] https://doi.org/10.1038/sdata.2015.9 - Charting the complete elastic properties of inorganic crystalline compounds
[180] https://doi.org/10.1098/rspa.1948.0045 - A theory of the yielding and plastic flow of anisotropic metals
[181] https://doi.org/10.1080/14786445108561065 - XLVI. A theory of the plastic distortion of a polycrystalline aggregate under combined stresses.
[184] https://doi.org/10.1016/j.actamat.2009.10.058 - Overview of constitutive laws, kinematics, homogenization and multiscale methods in crystal plasticity finite-element modeling: Theory, experiments, applications
[185] https://doi.org/10.1088/0370-1301/64/9/303 - The Deformation and Ageing of Mild Steel: III Discussion of Results
[186] https://doi.org/10.1038/35328 - Softening of nanocrystalline metals at very small grain sizes
[187] https://doi.org/10.1080/09506608.2016.1191808 - Six decades of the Hall-Petch effect - a survey of grain-size strengthening studies on pure metals
[188] https://doi.org/10.1016/0001-6160%2863%2990213-X - Substitutional solution hardening
[189] https://doi.org/10.1002/pssb.19700410221 - A Statistical Theory of Solid Solution Hardening
[190] https://doi.org/10.1016/0079-6425%2863%2990010-0 - Precipitation hardening
[192] https://doi.org/10.1098/rsta.1921.0006 - VI. The phenomena of rupture and flow in solids
[194] https://doi.org/10.1115/1.4011547 - Analysis of Stresses and Strains Near the End of a Crack Traversing a Plate
[195] https://doi.org/10.1115/1.3601206 - A Path Independent Integral and the Approximate Analysis of Strain Concentration by Notches and Cracks
[197] https://doi.org/10.1038/nmat3115 - The conflicts between strength and toughness
[199] https://store.astm.org/e0399-23.html - ASTM E399-23: Standard Test Method for Linear-Elastic Plane-Strain Fracture Toughness K_Ic of Metallic Materials
[202] https://doi.org/10.1115/1.3656900 - A Critical Analysis of Crack Propagation Laws
[205] https://doi.org/10.1038/s41586-024-07048-1 - High fatigue resistance in a titanium alloy via near-void-free 3D printing
[206] https://doi.org/10.1063/1.1699681 - Diffusional Viscosity of a Polycrystalline Solid
[207] https://doi.org/10.1115/1.4015909 - A Time-Temperature Relationship for Rupture and Creep Stresses
[208] https://doi.org/10.1063/1.1722747 - Steady-State Creep through Dislocation Climb
[209] https://doi.org/10.1063/1.1702656 - A Model for Boundary Diffusion Controlled Creep in Polycrystalline Materials
[216] https://store.astm.org/g0102-23.html - ASTM G102-23: Standard Practice for Calculation of Corrosion Rates and Related Information from Electrochemical Measurements
[217] https://doi.org/10.1007/BF01339455 - Ueber die Quantenmechanik der Elektronen in Kristallgittern
[219] https://doi.org/10.1088/0370-1298/62/7/303 - The Basis of the Electron Theory of Metals, with Special Reference to the Transition Metals
[220] https://doi.org/10.1103/RevModPhys.82.3045 - Colloquium : Topological insulators
[222] https://doi.org/10.1109/55.43098 - Power semiconductor device figure of merit for high-frequency applications
[223] https://doi.org/10.1109/TPEL.2013.2268900 - A Survey of Wide Bandgap Power Semiconductor Devices
[224] https://doi.org/10.1063/1.5006941 - A review of Ga2O3 materials, processing, and devices
[229] https://doi.org/10.1063/1.3634052 - Ferroelectricity in hafnium oxide thin films
[230] https://doi.org/10.1038/s41578-022-00431-2 - The fundamentals and applications of ferroelectric HfO2
[231] https://doi.org/10.26599/JAC.2024.9220916 - Optimization of ferroelectricity and endurance of hafnium zirconium oxide thin films by controlling element inhomogeneity
[238] https://doi.org/10.1103/PhysRevX.12.031042 - Beyond Conventional Ferromagnetism and Antiferromagnetism: A Phase with Nonrelativistic Spin and Crystal Rotation Symmetry
[239] https://doi.org/10.1038/s41586-023-06907-7 - Altermagnetic lifting of Kramers spin degeneracy
[244] https://doi.org/10.1021/acs.jpclett.8b02892 - How To Correctly Determine the Band Gap Energy of Modified Semiconductor Photocatalysts Based on UV-Vis Spectra
[245] https://doi.org/10.1038/s42254-025-00889-3 - Limitations and possibilities of topological photonics
[249] https://doi.org/10.1063/1.2822891 - Intrinsic lattice thermal conductivity of semiconductors from first principles
[252] https://doi.org/10.1038/nature13184 - Ultralow thermal conductivity and high thermoelectric figure of merit in SnSe crystals
[253] https://doi.org/10.1126/science.adt0831 - Extending the temperature range of the Cmcm phase in SnSe thermoelectrics
[259] https://doi.org/10.1038/s41586-023-06408-7 - Signatures of superconductivity near 80 K in a nickelate under high pressure
[260] https://doi.org/10.1038/s41586-025-08755-z - Ambient-pressure superconductivity onset above 40 K in (La,Pr)3Ni2O7 films
[261] https://doi.org/10.1038/s41567-025-02822-y - A metallic room-temperature d-wave altermagnet
[264] https://doi.org/10.1103/physrev.56.978 - The Scherrer Formula for X-Ray Particle Size Determination
[267] https://doi.org/10.1107/s0021889813003531 - GSAS-II : the genesis of a modern open-source all purpose crystallography software package
[268] https://doi.org/10.1107/s0021889813005190 - PDFgetX3 : a rapid and highly automatable program for processing powder diffraction data into total scattering pair distribution functions
[271] https://doi.org/10.4028/www.scientific.net/ssp.160.63 - Texture Analysis with MTEX - Free and Open Source Software Toolbox
[278] https://doi.org/10.1017/s1431927621000477 - py4DSTEM: A Software Package for Four-Dimensional Scanning Transmission Electron Microscopy Data Analysis
[279] https://doi.org/10.5281/ZENODO.592838 - hyperspy/hyperspy: v2.6.0
[280] https://doi.org/10.1126/science.abg2533 - Electron ptychography achieves atomic-resolution limits set by lattice vibrations
[281] https://doi.org/10.1038/s41586-024-07482-1 - Visualization of oxygen vacancies and self-doped ligand holes in La3Ni2O7-δ
[282] https://doi.org/10.1038/s41467-025-56215-z - Atomically resolved imaging of radiation-sensitive metal-organic frameworks via electron ptychography
[283] https://doi.org/10.1038/s41467-026-74135-4 - Electron ptychography reveals correlated lattice vibrations at atomic resolution
[289] https://srdata.nist.gov/xps - NIST X-ray Photoelectron Spectroscopy Database (SRD 20)
[290] https://doi.org/10.1116/6.0000057 - XPS guide: Charge neutralization and binding energy referencing for insulating samples
[302] https://doi.org/10.1038/s41467-025-55821-1 - Mechanism of stable lithium plating and stripping in a metal-interlayer-inserted anode-less solid-state lithium metal battery
[308] https://doi.org/10.1146/annurev-matsci-080222-123648 - Circular Steel for Fast Decarbonization: Thermodynamics, Kinetics, and Microstructure Behind Upcycling Scrap into High-Performance Sheet Steel
[314] https://doi.org/10.1002/adem.200300567 - Nanostructured High-Entropy Alloys with Multiple Principal Elements: Novel Alloy Design Concepts and Outcomes
[315] https://doi.org/10.1016/j.actamat.2016.08.081 - A critical review of high entropy alloys and related concepts
[318] https://doi.org/10.1126/science.adn2428 - Kink bands promote exceptional fracture resistance in a NbTaTiHf refractory medium-entropy alloy
[324] https://doi.org/10.1016/j.scriptamat.2025.117027 - Self-catalytic flash sintering: A versatile approach for energy-efficient sintering and enhanced densification of ceramics
[332] https://doi.org/10.1002/pen.760160512 - The Halpin-Tsai equations: A review
[343] https://doi.org/10.1038/nenergy.2016.141 - A solid future for battery development
[344] https://doi.org/10.1038/s41560-023-01208-9 - Challenges in speeding up solid-state battery development
[345] https://doi.org/10.1038/s41586-025-09153-1 - A cost-effective all-in-one halide material for all-solid-state batteries
[346] https://doi.org/10.1038/s41578-025-00817-y - Understanding solid-state battery electrolytes using atomistic modelling and machine learning
[347] https://doi.org/10.1063/1.1736034 - Detailed Balance Limit of Efficiency of p-n Junction Solar Cells
[349] https://doi.org/10.1038/s41586-025-09333-z - Efficient perovskite/silicon tandem with asymmetric self-assembly molecule
[380] https://doi.org/10.1016/j.actamat.2016.07.019 - Additive manufacturing of metals
[382] https://doi.org/10.1016/j.pmatsci.2017.10.001 - Additive manufacturing of metallic components - Process, structure and properties
[385] https://doi.org/10.1016/j.jmapro.2025.05.058 - Enhancing powder bed quality in laser powder bed fusion: A review of monitoring, data processing, and adaptive control strategies
[390] https://doi.org/10.1051/jp4:1993701 - Materials selection in mechanical design
[392] https://doi.org/10.1016/j.jclepro.2018.08.279 - Assessment of hydrogen direct reduction for fossil-free steelmaking
[394] https://doi.org/10.1021/acs.chemrev.2c00799 - The Materials Science behind Sustainable Metals and Alloys
[395] https://doi.org/10.1103/physrev.136.b864 - Inhomogeneous Electron Gas
[396] https://doi.org/10.1103/physrev.140.a1133 - Self-Consistent Equations Including Exchange and Correlation Effects
[399] https://doi.org/10.1103/physrevb.54.11169 - Efficient iterative schemes for ab initio total-energy calculations using a plane-wave basis set
[400] https://doi.org/10.1088/0953-8984/21/39/395502 - QUANTUM ESPRESSO: a modular and open-source software project for quantum simulations of materials
[402] https://doi.org/10.1063/1.4812323 - Commentary: The Materials Project: A materials genome approach to accelerating materials innovation
[404] https://doi.org/10.1103/physrevlett.115.036402 - Strongly Constrained and Appropriately Normed Semilocal Density Functional
[405] https://doi.org/10.1021/acs.jpclett.0c02405 - Accurate and Numerically Efficient r2SCAN Meta-Generalized Gradient Approximation
[406] https://doi.org/10.1063/5.0182685 - GPAW: An open Python package for electronic structure calculations
[412] https://doi.org/10.1088/1361-648x/aa680e - The atomic simulation environment-a Python library for working with atoms
[413] https://doi.org/10.1016/j.cpc.2021.108171 - LAMMPS - a flexible simulation tool for particle-based materials modeling at the atomic, meso, and continuum scales
[414] https://doi.org/10.1016/0001-6160%2879%2990196-2 - A microscopic theory for antiphase boundary motion and its application to antiphase domain coarsening
[416] https://doi.org/10.1016/j.softx.2020.100430 - MOOSE: Enabling massively parallel multiphysics simulation
[417] https://doi.org/10.1038/s41524-020-0298-5 - PRISMS-PF: A general framework for phase-field modeling with a matrix-free finite element method
[418] https://doi.org/10.1126/science.277.5330.1237 - Computational Design of Hierarchically Structured Materials
[419] https://doi.org/10.17226/12199 - Integrated Computational Materials Engineering: A Transformational Discipline for Improved Competitiveness and National Security
[420] https://doi.org/10.1016/j.commatsci.2018.04.030 - DAMASK - The Düsseldorf Advanced Material Simulation Kit for modeling multi-physics crystal plasticity, thermal, and damage phenomena from the single crystal up to the component scale
[424] https://arxiv.org/abs/2206.07697 - MACE: Higher Order Equivariant Message Passing Neural Networks for Fast and Accurate Force Fields
[425] https://doi.org/10.1038/s43588-022-00349-3 - A universal graph deep learning interatomic potential for the periodic table
[426] https://doi.org/10.1038/s42256-023-00716-3 - CHGNet as a pretrained universal neural network potential for charge-informed atomistic modelling
[427] https://arxiv.org/abs/2306.12059 - EquiformerV2: Improved Equivariant Transformer for Scaling to Higher-Degree Representations
[428] https://arxiv.org/abs/2401.00096 - A foundation model for atomistic materials chemistry
[429] https://arxiv.org/abs/2405.04967 - MatterSim: A Deep Learning Atomistic Model Across Elements, Temperatures and Pressures
[430] https://doi.org/10.1021/acs.jctc.4c00190 - Scalable Parallel Algorithm for Graph Neural Network Interatomic Potentials in Molecular Dynamics Simulations
[431] https://arxiv.org/abs/2410.12771 - Open Materials 2024 (OMat24) Inorganic Materials Dataset and Models
[432] https://arxiv.org/abs/2410.22570 - Orb: A Fast, Scalable Neural Network Potential
[433] https://arxiv.org/abs/2502.12147 - Learning Smooth and Expressive Interatomic Potentials for Physical Property Prediction
[434] https://arxiv.org/abs/2506.23971 - UMA: A Family of Universal Models for Atoms
[435] https://doi.org/10.1038/s42256-025-01055-1 - A framework to evaluate machine learning crystal stability predictions
[436] https://arxiv.org/abs/2110.06197 - Crystal Diffusion Variational Autoencoder for Periodic Material Generation
[437] https://arxiv.org/abs/2309.04475 - Crystal Structure Prediction by Joint Equivariant Diffusion
[438] https://doi.org/10.1038/s41586-023-06735-9 - Scaling deep learning for materials discovery
[439] https://arxiv.org/abs/2406.04713 - FlowMM: Generating Materials with Riemannian Flow Matching
[440] https://doi.org/10.1038/s41467-024-54639-7 - Crystal structure generation with autoregressive large language modeling
[441] https://doi.org/10.1038/s41586-025-08628-5 - A generative model for inorganic materials design
[444] https://doi.org/10.1038/s41586-023-06734-w - An autonomous laboratory for the accelerated synthesis of inorganic materials
[445] https://doi.org/10.1021/acs.chemrev.4c00055 - Self-Driving Laboratories for Chemistry and Materials Science
[446] https://doi.org/10.1103/PRXEnergy.3.011002 - Challenges in High-Throughput Inorganic Materials Prediction and Autonomous Synthesis
[447] https://doi.org/10.1021/acs.chemmater.4c00643 - Artificial Intelligence Driving Materials Discovery? Perspective on the Article: Scaling Deep Learning for Materials Discovery
[448] https://doi.org/10.1038/s41586-025-09992-y - Author Correction: An autonomous laboratory for the accelerated synthesis of inorganic materials
[449] https://doi.org/10.1039/D6MH00268D - Continued challenges in high-throughput materials predictions: MatterGen predicts compounds from the training dataset
[450] https://doi.org/10.1126/sciadv.1600225 - The thermodynamic scale of inorganic crystalline metastability
[451] https://doi.org/10.1126/sciadv.aaq0148 - Thermodynamic limit for synthesis of metastable inorganic materials
[452] https://doi.org/10.1038/s41524-020-00362-y - A critical examination of compound stability predictions from machine-learned formation energies
[453] https://doi.org/10.1021/jacs.0c07384 - Structure-Based Synthesizability Prediction of Crystals Using Partially Supervised Learning
[454] https://doi.org/10.1126/science.1158722 - Insights into Current Limitations of Density Functional Theory
[455] https://doi.org/10.1103/PhysRevB.23.5048 - Self-interaction correction to density-functional approximations for many-electron systems
[456] https://doi.org/10.1103/PhysRevB.73.195107 - Oxidation energies of transition metal oxides within the GGA + U framework
[457] https://doi.org/10.1103/PhysRevB.84.045115 - Formation enthalpies by mixing GGA and GGA + U calculations
[458] https://doi.org/10.1103/PhysRevB.85.155208 - Accuracy of density functional theory in predicting formation energies of ternary oxides from binary oxides and its implication on phase stability
[459] https://doi.org/10.1038/npjcompumats.2015.10 - The Open Quantum Materials Database (OQMD): assessing the accuracy of DFT formation energies
[460] https://doi.org/10.1103/PhysRevMaterials.2.063801 - Performance of the strongly constrained and appropriately normed density functional for solid-state materials
[461] https://doi.org/10.1103/PhysRevMaterials.6.013801 - Performance comparison of r2SCAN and SCAN metaGGA density functionals for solid materials via an automated, high-throughput computational workflow
[462] https://doi.org/10.1021/acs.jctc.9b00322 - Large-Scale Benchmark of Exchange-Correlation Functionals for the Determination of Electronic Band Gaps of Solids
[463] https://doi.org/10.1126/science.aah5975 - Density functional theory is straying from the path toward the exact functional
[464] https://doi.org/10.1126/science.aad3000 - Reproducibility in density functional theory calculations of solids
[465] https://doi.org/10.1038/s42254-023-00655-3 - How to verify the precision of density-functional-theory implementations via reproducible and universal workflows
[466] https://doi.org/10.1103/PhysRevB.79.134106 - Ab initio up to the melting point: Anharmonicity and vacancies in aluminum
[467] https://doi.org/10.1038/s41524-024-01500-6 - Systematic softening in universal machine learning interatomic potentials
[468] https://doi.org/10.48550/arXiv.2210.07237 - Forces are not Enough: Benchmark and Critical Evaluation for Machine Learning Force Fields with Molecular Simulations
[469] https://doi.org/10.48550/arXiv.2412.11569 - The dark side of the forces: assessing non-conservative force models for atomistic machine learning
[470] https://doi.org/10.1038/s41524-025-01650-1 - Universal machine learning interatomic potentials are ready for phonons
[471] https://doi.org/10.1021/acsami.4c03815 - Performance Assessment of Universal Machine Learning Interatomic Potentials: Challenges and Directions for Materials' Surfaces
[472] https://doi.org/10.1063/5.0139611 - How to validate machine-learned interatomic potentials
[473] https://doi.org/10.1088/2632-2153/ac9955 - How robust are modern graph neural network potentials in long and hot molecular dynamics simulations?
[474] https://doi.org/10.1038/s43588-023-00561-9 - Recent advances and outstanding challenges for machine learning interatomic potentials
[475] https://doi.org/10.1039/d4dd00027g - EGraFFBench: evaluation of equivariant graph neural network force fields for atomistic simulations
[476] https://doi.org/10.1021/acsmaterialslett.5c00093 - CHIPS-FF: Evaluating Universal Machine Learning Force Fields for Material Properties
[477] https://doi.org/10.1088/2515-7639/ae2ba8 - Universal machine learning potentials under pressure
[478] https://doi.org/10.1002/smll.202503956 - Screening of Material Defects using Universal Machine-Learning Interatomic Potentials
[479] https://doi.org/10.1038/nature23894 - 3D printing of high-strength aluminium alloys
[480] https://doi.org/10.1126/science.aav4687 - Keyhole threshold and morphology in laser melting revealed by ultrahigh-speed x-ray imaging
[481] https://doi.org/10.1126/science.abd1587 - Critical instability at moving keyhole tip generates porosity in laser melting
[482] https://doi.org/10.1016/j.pmatsci.2020.100724 - Defects in additive manufactured metals and their effect on fatigue performance: A state-of-the-art review
[483] https://doi.org/10.1016/j.actamat.2016.02.014 - Laser powder-bed fusion additive manufacturing: Physics of complex melt flow and formation mechanisms of pores, spatter, and denudation zones
[484] https://doi.org/10.1016/j.ijfatigue.2017.01.001 - Additive manufacturing of fatigue resistant materials: Challenges and opportunities
[485] https://doi.org/10.1016/j.addma.2019.02.020 - An overview of residual stresses in metal powder bed fusion
[486] https://doi.org/10.1016/j.ijfatigue.2016.07.005 - Additive manufacturing in the context of structural integrity
[487] https://doi.org/10.1016/j.matdes.2019.108385 - Effects of defects on mechanical properties in metal additive manufacturing: A review focusing on X-ray tomography insights
[488] https://doi.org/10.1016/j.matdes.2017.11.021 - Anisotropy and heterogeneity of microstructure and mechanical properties in metal additive manufacturing: A critical review
[489] https://doi.org/10.1007/s11837-015-1810-0 - Overview of Materials Qualification Needs for Metal Additive Manufacturing
[490] https://doi.org/10.1002/aenm.201701003 - Mechanism of Lithium Metal Penetration through Inorganic Solid Electrolytes
[491] https://doi.org/10.1038/s41563-021-00967-8 - Visualizing plating-induced cracking in lithium-anode solid-electrolyte cells
[492] https://doi.org/10.1038/s41586-023-05970-4 - Dendrite initiation and propagation in lithium metal solid-state batteries
[493] https://doi.org/10.1038/s41563-019-0438-9 - Critical stripping current leads to dendrite formation on plating in lithium anode solid electrolyte cells
[494] https://doi.org/10.1021/acs.chemrev.0c00431 - Physicochemical Concepts of the Lithium Metal Anode in Solid-State Batteries
[495] https://doi.org/10.1021/acsenergylett.1c00445 - Challenges for and Pathways toward Li-Metal-Based All-Solid-State Batteries
[496] https://doi.org/10.1002/aenm.201903253 - Stack Pressure Considerations for Room-Temperature All-Solid-State Lithium Metal Batteries
[497] https://doi.org/10.1038/s41560-019-0529-5 - Consensus statement for stability assessment and reporting for perovskite photovoltaics based on ISOS procedures
[498] https://doi.org/10.1021/acs.chemrev.8b00336 - Understanding Degradation Mechanisms and Improving Stability of Perovskite Photovoltaics
[499] https://doi.org/10.1039/d5na00622h - Report on the relevance of perovskite module outdoor ageing performance and indoor UV degradation trend
[500] https://doi.org/10.1016/j.actamat.2013.01.042 - Relative effects of enthalpy and entropy on the phase stability of equiatomic high-entropy alloys
[501] https://doi.org/10.1080/09506608.2016.1180020 - High-entropy alloys: a critical assessment of their founding principles and future prospects
[502] https://doi.org/10.1038/533452a - 1,500 scientists lift the lid on reproducibility
[503] https://doi.org/10.1016/j.pmatsci.2019.100591 - X-ray photoelectron spectroscopy: Towards reliable binding energy referencing
[504] https://doi.org/10.1002/anie.201916000 - Compromising Science by Ignorant Instrument Calibration - Need to Revisit Half a Century of Published XPS Data
[505] https://doi.org/10.1063/5.0086359 - A step-by-step guide to perform x-ray photoelectron spectroscopy
[506] https://doi.org/10.1016/j.micron.2019.01.005 - Radiation damage to organic and inorganic specimens in the TEM
[507] https://doi.org/10.1154/1.2179804 - R factors in Rietveld analysis: How good is good enough?
[508] https://doi.org/10.1021/acs.jpcc.3c05684 - Superionic Phase Transition of Copper(I) Sulfide and Its Implication for Purported Superconductivity of LK-99
[509] https://doi.org/10.1063/5.0172755 - Single crystal synthesis, structure, and magnetism of Pb10- x Cu x (PO4)6O
[510] https://doi.org/10.1007/s11433-023-2201-9 - Ferromagnetic half levitation of LK-99-like synthetic samples
[511] https://doi.org/10.1021/acs.jpcc.5c08003 - Examination of Replicate Syntheses of Metal Organic Frameworks as a Window into Reproducibility in Materials Chemistry
[512] https://doi.org/10.1038/d41586-023-02585-7 - LK-99 isn't a superconductor - how science sleuths solved the mystery
[513] https://doi.org/10.1038/s41586-022-05294-9 - Retraction Note: Room-temperature superconductivity in a carbonaceous sulfur hydride
[514] https://doi.org/10.1038/s41586-023-06774-2 - Retraction Note: Evidence of near-ambient superconductivity in a N-doped lutetium hydride
[515] https://doi.org/10.1038/nature17439 - Machine-learning-assisted materials discovery using failed experiments
[516] https://doi.org/10.1038/s41586-019-1540-5 - Anthropogenic biases in chemical reaction data hinder exploratory inorganic synthesis
