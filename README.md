# Does optimal ocean conservation exist?

**Opportunities and risks of applying spatial optimization algorithms to BBNJ priorities**

------------------------------------------------------------------------

## Context

The oceans cover 70% of the world's surface. They contain rich biodiversity and sustain vast marine ecosystems. They also provide important economic, social, cultural, scientific and food benefits to humanity. However, increasing pressure from pollution, climate change, overexploitation and human disturbances is threatening the health of our oceans.

In response to such threats, a target was set in 2022 under the **Kunming-Montreal Global Biodiversity Framework** to protect and conserve **30% of the Earth's land, waters and seas by 2030**. Almost 200 countries adopted this framework. However, establishing and governing such protected areas over the vast ocean has proven particularly difficult. Today, only 3.5% of the global ocean is defined as effectively protected.

The **Biodiversity Beyond National Jurisdiction (BBNJ) Agreement**, which entered into force in January 2026, is helping push progress towards the 2030 goal on the oceans. This treaty provides a legal framework for establishing Marine Protected Areas (MPAs) in international waters. This effort is especially relevant when considering that the majority of oceans lie outside of national jurisdiction, on the so-called "high seas", and are governed through a mix of international maritime treaties and "laws of the sea". The BBNJ Agreement provides much-needed guidance for how nations can work together to protect these common marine areas. Nations can now propose MPAs in international waters, where prioritization is given to areas that:

- contain rare or unique ecosystems, habitats or species
- are important for reproduction, spawning, breeding or migration
- support **endangered or threatened species and habitats**
- are particularly sensitive to human activities
- have high **biological productivity**
- have high **species or habitat diversity**
- are relatively undisturbed by human activities
- are important for maintaining ecological connections between habitats or populations
- represent important marine ecosystems and habitats

## Our Input and Methods

Our research will input the BBNJ area prioritization criteria into an optimization model to identify areas that maximize ocean conservation benefit within a fixed area budget (30%). To do this, we will use the [`prioritizr`](https://prioritizr.net/) package in R, which applies mixed integer linear programming techniques.

By varying the prioritization criteria and weights, we will compare different scenarios for protection of the world's oceans. We aim to identify areas which appear to offer benefits across several protection criteria, and those that appear to carry significant importance for only one or a few criteria.

All layers are put on one equal-area grid (World Mollweide, 100 km x 100 km cells) and clipped to the high seas. We then compare our plans with the real world: expert-identified Ecologically or Biologically Significant Marine Areas (EBSAs), existing MPAs, and fishing activity. We also test how the plan changes when heavily fished areas are penalised.

Lastly, we will critically discuss where blind spots and injustices could arise from the available data and the optimization algorithm when they are applied in the context of ocean conservation.

## Data

| Criterion | Source(s) |
|----|----|
| Species occurrence and richness | [AquaMaps](https://www.aquamaps.org/) |
| Endangered or threatened species | [IUCN Red List](https://www.iucnredlist.org/resources/spatial-data-download) |
| Biological productivity (phytoplankton biomass) | [Bio-ORACLE](https://www.bio-oracle.org/index.php): assembled satellite-based and in situ measured data |
| High seas locations | Marine Regions High Seas v2, via [Ocean Data Platform](https://app.hubocean.earth/catalog/dataset/1a277dbf-642a-464e-b8c7-a06b9faaa9b5) |

Our results are compared with:

| Comparison | Source |
|----|----|
| EBSAs | [UNEP-WCMC](https://data-gis.unep-wcmc.org/portal/home/item.html?id=deb4e8c91e154601be4b640933eed8eb) |
| Existing MPAs | [WDPA, Protected Planet](https://www.protectedplanet.net/en/data/wdpca?tab=WDPCA) |
| Fishing activity | [Global Fishing Watch, AIS Apparent Fishing Effort v3](https://zenodo.org/records/14982712) |

Raw data is not included in this repository due to file size and licence terms (IUCN, WDPA, Global Fishing Watch).

## Repository Structure

- `get_data/`: scripts that download and prepare each layer (`get_richness.qmd`, `get_endangered.qmd`, `get_productivity.qmd`)
- `data/`: prepared layers on the common grid
- `analysis.qmd`: optimization plans and comparisons

## Main Sources

- CBD (2022). *Kunming-Montreal Global Biodiversity Framework*, Decision 15/4. <https://www.cbd.int/doc/decisions/cop-15/cop-15-dec-04-en.pdf>
- United Nations (2023). *Agreement under the United Nations Convention on the Law of the Sea on the Conservation and Sustainable Use of Marine Biological Diversity of Areas beyond National Jurisdiction (BBNJ Agreement)*. <https://www.un.org/bbnjagreement>
- For the Ocean. *Why 30x30?* <https://for-the-ocean.org/why-30x30/>
- *Marine 30x30 Dashboard*. <https://for-the-ocean.org/marine-30-30-dashboard>
- *MPAtlas*. <https://mpatlas.org/>
- SkyTruth. *30x30 Progress Tracker*. <https://30x30.skytruth.org/progress-tracker>
