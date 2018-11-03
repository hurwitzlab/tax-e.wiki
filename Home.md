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

From the EBI biomes which have been run with pipeline 2.0 we have the following in their biome hierarchy with: the number of processed samples, link to ENVO biome term:

```
Marine 1007 -> marine biome
   Oceanic 630 -> ocean biome 
      Photic zone 344 -> oceanic pelagic zone biome
      Sediment 26
   Intertidal zone 38
      Coral reef 17 -> marine coral reef biome
      Estuary 16 -> estuarine biome
   Hydrothermal vents 61 -> marine hydrothermal vent biome
      Sediment 15

```

