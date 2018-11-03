Welcome to the tax-e wiki! Documentation for the project. 

The writeup for this work can be found [here](https://docs.google.com/document/d/1J6SCoiwxTXSvKg5EknuATKjOgYAXvx4UixUEgjr2WJI/edit)


## Dataset selection

Two datasets of varying levels of hierarchical heterogeneity will be selected. 

### Low Hierarchial Resolution dataset

The first will compare Marine, Human Digestive system, Soil, and Wastewater. I'm wondering if it would be better to take terms from there broad level classes which are annotated at slightly deeper taxonomy levels for example instead of just Marine we could take a mix of EBI_MGnfy biomes which are subclasses of Marine biome, e.g. Oceanic Coastal and or Hydrothermal Vent. or Environmental/Aquatic/ Marine and Freshwater. 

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


```
marine biome -> Marine (28945)
   estuarine biome  -> Estuary (170)
   marine salt marsh biome -> Salt marsh (387)
   marine pelagic biome -> Pelagic (229)
      neritic pelagic zone biome -> Neritic zone (69)
      oceanic pelagic zone biome -> Photic zone (407)
   marine benthic biome  -> Benthic (234)                                                   
      marine neritic benthic zone biome                                                     
      marine bathyal zone biome                     
      marine abyssal zone biome -> Abyssal plane (1146)                           
      marine hadal zone biome                             
      marine reef biome
         marine coral reef biome -> Coral reef (976)                                                  
      marine hydrothermal vent biome
         marine black smoker biome
         marine white smoker biome
         marine ultramafic hydrothermal vent biome
         marine basaltic hydrothermal vent biome                                
      marine cold seep biome -> Cold seeps (604)
   epeiric sea biome 
   marginal sea biome -> Marginal Sea (307)
      temperate marginal sea biome
      tropical marginal sea biome
   mediterranean sea biome 
   ocean biome 
   marine upwelling biome
```