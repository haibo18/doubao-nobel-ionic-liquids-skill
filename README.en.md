# Ionic Liquids (Room-Temperature Molten Salts): Designer Ionic Solvents and Electrolytes

- Date: 2026-12-06 13:08 (Asia/Shanghai)
- Field: Chemistry — green chemistry / solvent and electrolyte materials
- Status: Open — formal statement, NOT proved

## Background

Ionic liquids (ILs) are molten salts composed entirely of organic or inorganic cations and anions, melting below about 100 °C, often called room-temperature molten salts. Unlike molecular solvents, their liquid state arises from large, asymmetric, flexible and charge-delocalized ions that weaken the lattice energy, so properties can be tuned at the molecular level through cation–anion combinations.

Milestones in the publicly documented line of research include:

- In 1914, Walden reported ethylammonium nitrate, [EtNH3]NO3, regarded as one of the earliest room-temperature molten salts.
- First-generation chloroaluminate ionic liquids emerged in aluminum electrolysis/polishing research in the 1950s; Wilkes and Levisky reported dialkylimidazolium chloroaluminate melts in Inorganic Chemistry 21, 1263 (1982), used for electrochemistry, spectroscopy and synthesis.
- In 1992, Wilkes and Zaworotko reported air- and water-stable 1-ethyl-3-methylimidazolium ([Emim]+) ionic liquids with anions such as BF4−, PF6− and NO3− in J. Chem. Soc., Chem. Commun., 965, marking the start of second-generation ILs.
- Around 2001, Rogers, Davis and co-workers introduced task-specific ionic liquids (TSILs), in which functional groups are built into the ion structure to direct coordination, separation or catalytic ability.
- Representative researchers include Kenneth R. Seddon (QUILL, Belfast; reaction chemistry and industrial applications), Tom Welton (Imperial College London; solvent behavior and a cautious examination of the so-called IL effect), Robin D. Rogers (functionalization and separation applications), and Douglas R. MacFarlane (Monash University; electrochemistry and new-energy electrolytes).

The field combines foundational chemistry (inter-ion interactions, hydrogen-bond networks, liquid structure and thermodynamics) with industrial value (green solvents, battery and electrodeposition electrolytes, extraction and separation, catalysis media, lubrication and heat-transfer fluids). Its public visibility and impact have long stood at the frontier of chemical materials; as of this repository, the direction has not yet received the Nobel Prize in Chemistry.

## Proposition

Core open problem: how can the melting point, viscosity, polarity, coordinating ability, electrochemical window and stability of an ionic liquid be predicted and tuned quantitatively from the structural features of its cation and anion?

Plain-language statement: given a set of candidate ions (cations such as imidazolium, pyridinium, quaternary ammonium, quaternary phosphonium and pyrrolidinium; anions such as halides, tetrafluoroborate, hexafluorophosphate and bis(trifluoromethanesulfonyl)imide), is there a transferable structure–property relationship that lets researchers design low-melting, low-viscosity, wide-electrochemical-window and environmentally acceptable ILs for a target use, without exhaustive trial-and-error screening?

Formal target (corresponding to the open-proposition stub in Topic.lean): let candidateStatement denote “there exists a predictable design rule from ion structure to bulk solvent properties.” Only empirical rules and local models exist today; a complete, extrapolatable quantitative rule has not been established, so the proposition is marked as an open goal.

## Expected Contribution

- Theoretical: deepen the understanding of how Coulomb interactions, hydrogen bonding, van der Waals forces and configurational entropy jointly determine melting points and transport properties in ionic liquids, linking molten-salt physical chemistry to molecular-solvent thermodynamics.
- Applied: provide a predictable materials-design route for sustainable solvents, next-generation battery and supercapacitor electrolytes, metal extraction and separation, homogeneous/heterogeneous catalysis media, and functional lubricants and heat-transfer fluids.
- Methodological: quantitative structure–property relationships can be combined with computational chemistry, machine-learning potentials and high-throughput experiments to accelerate IL screening for specific processes.

## Limits and Risks

- Evidence strength: current conclusions are mostly empirical correlations and measurements on limited systems; a quantitative, extrapolatable law that “ion structure determines properties” has not closed. Empirical trends must not be presented as universal laws.
- Early claims of “zero vapor pressure and necessarily green” have been revised by later work: some ILs have measurable volatility, viscosity is generally high, some components are toxic or poorly biodegradable, and cost and large-scale recycling remain open problems.
- Whether a universal “ionic liquid effect” exists independently of specific ion pairs has long been questioned cautiously by Welton and others; most reaction differences are more likely a concrete combination of ion-pair structure, polarity and coordination environment.
- Some systems are sensitive to water, oxygen or temperature; long-term stability, side reactions and scale-up data are insufficient, and life-cycle assessment (LCA) often lags synthesis and performance studies.
- This repository does not treat any commercial process or product as an established result; application scenarios are directional only.

## References

1. Air and water stable ionic liquids in physical chemistry (covers Walden 1914 and first/second-generation history), Phys. Chem. Chem. Phys., RSC: https://pubs.rsc.org/en/content/articlehtml/2006/cp/b600519p
2. The making of iLiquids: the chemist's equivalent of the iPhone (Wilkes and Zaworotko 1992; Rogers/Davis TSIL 2001), Chem. Commun., RSC: https://pubs.rsc.org/cc/article/49/26/2594/389678/The-making-of-iLiquids-the-chemist-s-equivalent-of
3. Room Temperature Ionic Liquids lecture notes (Wilkes and Levisky 1982, Inorg. Chem. 21, 1263; Wilkes and Zaworotko 1992, Chem. Commun. 965), University of Illinois: https://chemistry.illinois.edu/system/files/inline-files/Babcock.pdf
4. Ionic liquids: history, conception, applications, and perspectives (Walden 1914 ethylammonium nitrate; generational evolution), Taylor & Francis, 2025: https://www.tandfonline.com/doi/full/10.1080/17518253.2025.2543910
5. Ionic liquid gels: catalysts for sustainability in synthesis, energy, electronics and medicine (Seddon reaction chemistry; MacFarlane electrochemistry line), Phil. Trans. R. Soc. A, 2024: https://royalsocietypublishing.org/rsta/article/384/2316/20240301/480881/Ionic-liquid-gels-catalysts-for-sustainability-in
6. Ionic liquids feature (Welton on solvent behavior and the IL effect), Royal Society of Chemistry: https://www.rsc.org/images/Ionic%20Liquids_tcm18-180509.pdf
7. Chiral Ionic Liquids: Structural Diversity, Properties and Applications in Selected Separation Techniques (terminology in 1996 and the 1992 stable-IL literature line), PMC: https://pmc.ncbi.nlm.nih.gov/articles/PMC7352568/

## Repository Structure

- README.md: Chinese abstract.
- README.en.md: English abstract, section-aligned with the Chinese version.
- Topic.lean: Lean 4 open-proposition stub under namespace NobelDaily.
- lakefile.toml: Lake configuration; defaultTargets and lean_lib are named NobelDaily.
- lean-toolchain: pinned Lean 4 toolchain version.
- .gitignore: ignores build artifacts and manifest files.
- CHANGELOG.md: bilingual version history.

## Production and Application Context (Directional)

- Typical preparation: alkylate the corresponding amine/imidazole/pyridine with an alkyl halide to obtain a halide salt, then introduce the target anion via anion metathesis (silver salt, ammonium salt or ion exchange) or acid–base neutralization, followed by dehydration, drying and purification. The melting point is lowered by increasing ion asymmetry, flexibility and charge delocalization, and by weakening the lattice energy.
- Application directions: organic synthesis and extraction/separation media, battery/supercapacitor/electrodeposition electrolytes, catalytic and functionalized reaction media, lubricants and heat-transfer fluids; specific formulations and processes must be validated experimentally and through engineering assessment.

## Honesty Boundary

- “Likely to be awarded” is a topic-selection judgment based on public visibility, impact and existing milestones. It is not a prediction of an actual award, nor does this repository claim original scientific research results.
- The cloud runtime has no Lean toolchain and no Mathlib cache; lake build passing is not guaranteed. The sorry in Topic.lean marks an open goal and does not represent a completed proof.
- This repository does not store or commit any credentials, tokens or passwords.

## License

Apache-2.0. See the license statement in the repository; copyright of literature and third-party materials remains with their original authors.
