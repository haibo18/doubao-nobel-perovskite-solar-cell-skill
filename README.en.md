# Perovskite Solar Cells: Solution-Processed Halide Perovskite Photovoltaics and Tandem Devices (Nobel-track candidate)

- Date: 2026-12-03 12:08 (Asia/Shanghai)
- Field: Chemistry
- Status: Open — formal statement, NOT proved
- Languages: [中文 README](./README.md) · [English README](./README.en.md)

## Background

Perovskite solar cells use an organometal halide semiconductor with a perovskite-type crystal structure as the light-absorbing layer; they belong to the third generation of photovoltaics. The name derives from the isostructure of the natural mineral calcium titanate (CaTiO₃), while the materials themselves are mostly synthetic.

**Efficiency progression**: In 2009, the Miyasaka group (Kojima et al.) reported the first perovskite photovoltaic device with a power conversion efficiency of about 3.8% (a 2006 bromide system reached about 2.2%, but devices were unstable). In 2011, the Park group reached 6.5% after TiO₂ surface treatment. The Grätzel group then introduced a solid-state hole-transporting material and raised efficiency to about 15% for the first time. In 2015, the Seok group achieved about 20.1% through composition optimization. In 2013, perovskite solar cells were named one of Science's top ten scientific breakthroughs of the year.

**Current level**: According to public reviews and reports in 2026, small-area single-junction perovskite cells reach about 28% lab efficiency; perovskite/silicon tandem cells exceed 35%; a monolithic all-perovskite tandem reported in November 2025? — November 2026 reached a certified steady-state efficiency of 30.8%, retaining over 85% of initial performance after 1,000 hours of continuous illumination.

**Material and process features**: the absorbing thin film can be deposited from a low-cost salt solution by spin-coating/coating, only about a hundred nanometres thick, far thinner than a silicon wafer. Changing the composition tunes the absorption wavelength, and layers can be stacked with silicon or wide-bandgap perovskite to form tandem cells that capture a broader band of sunlight.

## Open Proposition

Core open question (informal): can large-area, manufacturable devices simultaneously achieve high efficiency, long-term stability (moisture, heat, light resistance), and environmental safety (lead management), while reliably scaling small-area lab efficiency to module level?

Formal target (Lean 4 stub, see `Topic.lean`): state, in an abstract absorber–carrier-transport–device-output model, the property that the device maintains target efficiency and stability under given illumination and aging conditions. This is currently an open goal marked with `sorry`; it is not a completed proof.

Unresolved difficulties include: the perovskite is a "soft lattice" material sensitive to moisture, heat, and UV; uniform large-area film formation and module-level efficiency loss; management of lead toxicity and stability of lead-free (e.g. tin-based) alternatives; and outdoor long-term reliability data still being accumulated.

## Expected Contribution

If stability, large-area fabrication, and environmental safety are further resolved, perovskite and tandem cells could supplement or stack on crystalline-silicon PV at lower process cost, helping reduce renewable-energy costs; composition and interface engineering would also feed back into semiconductor physics and optoelectronic device design.

## Limitations and Risks

- Being a Nobel-track candidate is a topic selection based on public research heat, citation influence, and third-party candidate lists. It is **not a prize prediction**, and this repository reports no original research result.
- Efficiency records mostly come from small-area devices; large-area module efficiency, long-term outdoor lifetime, and lead-related environmental risks are not fully resolved, and industrialization conclusions await continued validation.
- Prize attribution is uncertain: the 2025 Chemistry Prize went to metal-organic frameworks (Kitagawa, Robson, Yaghi), and the 2026 Chemistry Prize was in asymmetric synthesis/autocatalysis; perovskite photovoltaics have not yet been recognized separately.
- The cloud runtime has no Lean toolchain or prebuilt Mathlib cache; `Topic.lean` is limited to what the core library can express, and `lake build` is **not guaranteed to pass**. `sorry` does not represent a completed proof.

## References

1. Baike: perovskite solar cells entry — first device in 2009, Science top-ten breakthrough in 2013, Grätzel group to 15%, Seok group 20.1% in 2015. https://m.baike.com/wiki/%E9%92%99%E9%92%9B%E7%9F%BF%E5%A4%AA%E9%98%B3%E8%83%BD%E7%94%B5%E6%B1%A0/20900844
2. Kepuchina: 3.8% in 2009; single-junction small-area about 28% (0.051 cm²), perovskite/silicon tandem over 35% (0.9994 cm²); low-cost solution process. https://www.kepuchina.cn/article/articleinfo?ar_id=763426&business_type=100&classify=0
3. Review "The emergence of perovskite solar cells": Miyasaka 2.2% in 2006 and 3.8% in 2009; Park 6.5% in 2011; Seok mixed-halide 12.3%. http://www.shturl.cc/5c6cd5b3c8310b2cddd0f6b1b33231fb1
4. Hubei Science Popularization (Kepuchina): soft-lattice stability bottleneck; single-junction about 28%; tandem theoretical limit about 46%; solution-process features. http://www.hast.org.cn/c/2026/11/26/164424.shtml
5. The Paper: 2026-11-30 all-perovskite tandem certified steady-state efficiency 30.8%, retaining over 85% after 1,000 hours of illumination. https://m.thepaper.cn/newsDetail_forward_34589217
6. The Paper (reposted on Toutiao): 2013 Science top-ten breakthrough; hundred-nanometre film; tandem stacking captures more spectral bands. http://m.toutiao.com/group/7236536907914609184/

## Repository Structure

```
├── README.md          # Chinese abstract
├── README.en.md      # English abstract
├── Topic.lean        # Lean 4 open-goal stub
├── lakefile.toml
├── lean-toolchain
└── CHANGELOG.md
```

## License

Documentation and code are distributed under Apache-2.0. Lean 4 and Mathlib remain the property of their respective rights holders.
