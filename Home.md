Welcome to the tax-e wiki! Documentation for the project. 

The writeup for this work can be found [here](https://docs.google.com/document/d/1J6SCoiwxTXSvKg5EknuATKjOgYAXvx4UixUEgjr2WJI/edit)


## Dataset selection

Two datasets of varying levels of hierarchical heterogeneity will be selected. 

### Low Hierarchial Resolution dataset

The first will compare Aquatic (marine and freshwater),Digestive systems (human and animal), Soil (0m, 1-100m), and Engineered systems (wastewater and food production). Where we will take 50 samples from each. 

Analyses with filters: pipeline_version:3.0, experiment_type:metagenomic

```
Environmental
   Aquatic
      Marine 1141
      Freshwater 264

   Terrestrial
      Soil 210
         soil [0-0m] (depth) 84 
         soil [1-100m] (depth) 50

Engineered
   Wastewater 105
   Food production 147

Host-associated
   Human
      Digestive system 1883
   Mammals
      Digestive system 956
```


### High Hierarchial Resolution dataset

From the EBI biomes which have been run with pipeline 2.0 we have the following in their biome hierarchy with: the number of processed samples, link to ENVO biome term: Cap the maximum number per category to 45. 

```
Marine 1007 -> marine biome
   Oceanic 630 -> ocean biome 
      Photic zone 344 -> oceanic pelagic zone biome
         Photic zone [-]
      Sediment 26
   Intertidal zone 38
      Coral reef 17 -> marine coral reef biome
      Estuary 16 -> estuarine biome
   Hydrothermal vents 61 -> marine hydrothermal vent biome
      Sediment 15

```

Alternative idea: 

```
marine biome -> Marine 1007 
   ocean biome -> Oceanic 630 (general)
   marine pelagic biome (no ref)
      oceanic pelagic zone biome -> Photic zone 344 (general) 
         oceanic sea surface microlayer biome (top 0.001m) -> Photic zone [0-1]m 85
         oceanic sea surface biome (not in ENVO)           -> Photic zone [2-20]m 86
         oceanic epipelagic zone biome surface-(200-250)m -> Oceanic [21-200]m 98
         oceanic mesopelagic zone biome 200-1000m         -> Oceanic [201-1000]m 53
         oceanic bathypelagic zone biome 1000-(2500or2700)m -> Oceanic [1001-2500]m 1
         oceanic abyssopelagic zone biome (2500-2700)-6000m
         oceanic hadal pelagic zone biome 6000m-10000m
         oceanic benthopelagic zone biome 100m above the seafloor

   marine benthic biome -> Sediment 26 (use Oceanic sediment as rep)  
      marine hydrothermal vent biome -> Hydrothermal vents 61 (most are between 1500 and 1550m depth)

      marine reef biome ((no reps)
         marine coral reef biome -> Coral reef 17

   estuarine biome  -> Estuary 16

   marine littoral zone (not biome but would fit here) -> Intertidal zone 38


```

