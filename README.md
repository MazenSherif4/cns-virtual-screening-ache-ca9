# Focused virtual screening against AChE (4M0E) and CA-IX (5FL4)

Inputs and prepared structures for a structure-based virtual screening campaign against two targets:
acetylcholinesterase (**4M0E**) and carbonic anhydrase IX (**5FL4**), screening a CNS-oriented
compound set plus a small designed ligand series.

## Targets

| Target | Structure | Co-ligand provided | Rationale |
| --- | --- | --- | --- |
| Acetylcholinesterase (AChE) | [4M0E](https://www.rcsb.org/structure/4M0E) | `coligand_ache.sdf` | Cholinergic target in neurodegeneration |
| Carbonic anhydrase IX (CA-IX) | [5FL4](https://www.rcsb.org/structure/5FL4) | `coligand_ca9.sdf` | Hypoxia-associated tumour target |

Each target directory carries its own `config.txt` defining the search box, and the co-crystallised
ligand needed for the redocking control.

## Ligand sets

| File | Contents |
| --- | --- |
| `ligands_library.sdf` / `ligands_library_opt.mdb` | Designed ligand series, before and after geometry optimisation |
| `s10_similar.sdf` | Similarity-expanded set around the S10 hit |
| `dopamine.sdf`, `norepinephrine.sdf` | Endogenous reference ligands |
| `cns_library.sdf` / `cns_opt.mdb` | Filtered CNS-oriented subset actually screened |
| `ligands_draft.cdx` | ChemDraw sketches of the designed series |

### Vendor library — not redistributed

The screening subset was drawn from the **Enamine CNS Library**. That file is a vendor-supplied
collection and is **not** included in this repository: it is covered by Enamine's own terms and is far
too large to version in git. Download it directly from [Enamine](https://enamine.net) and place it at
`ligand_structures/` before reproducing the filtering step. The derived subset `cns_library.sdf` is
provided so the screening itself can be repeated.

## Protocol

1. Prepare each receptor from the PDB entry (strip waters and the co-ligand, add hydrogens, assign charges).
2. **Redock the co-ligand** using the box in `config.txt` and confirm pose recovery before screening.
3. Screen the ligand set with GNINA, keeping the best pose per ligand.
4. Rank by CNN score, inspect the top poses for chemically sensible interactions, and carry forward only hits whose binding mode is interpretable.

Ranked output and hit-selection criteria belong in this README once a run is finalised.

## Licence

See `LICENSE`. PDB structures remain subject to the PDB's terms; the Enamine library is excluded and
remains subject to Enamine's terms.
