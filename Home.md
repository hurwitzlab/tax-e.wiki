Welcome to the tax-e wiki! Documentation for the project. 

The writeup for this work can be found [here](https://docs.google.com/document/d/1J6SCoiwxTXSvKg5EknuATKjOgYAXvx4UixUEgjr2WJI/edit)


## Dataset selection

Two datasets of varying levels of hierarchical heterogeneity will be selected. 

### Low Hierarchial Resolution dataset

The first will compare Marine, Human Digestive system, Soil, and Wastewater. I'm wondering if it would be better to take terms from there broad level classes which are annotated at slightly deeper taxonomy levels for example instead of just Marine we could take a mix of EBI_MGnfy biomes which are subclasses of Marine biome, e.g. Oceanic Coastal and or Hydrothermal Vent. or Environmental/Aquatic/ Marine and Freshwater. 

### High Hierarchial Resolution dataset

Looking at the EBI biomes which have been run with pipeline 3.0 we have the following in their biome hierarchy:

```
Marine (28945)
   Oceanic (7661)
      Abyssal plane (1146)
      Photic zone (407)
      Sediment (395)
      Benthic (234)
      Aphotic zone (62)
   Coastal (5745)
      Sediment (1563)
   Sediment (2590)
   Intertidal zone (2194)
      Coral reef (976)
      Oil-contaminated (408)
      Salt marsh (387)
      Estuary (170)
         Sediment (177)
   Sediment (139)
   Hydrothermal vents (1147)
      Sediment (228)
      Diffuse flow (162)
   Cold seeps (604)
      Sediment (74)
   Marginal Sea (307)
   Oil-contaminated sediment (230)
   Pelagic (229)
   Neritic zone (69)

```

The ENVO hierarchy looks like the following:

```
marine biome
   estuarine biome 
   marine salt marsh biome 
   marine pelagic biome
      neritic pelagic zone biome
      oceanic pelagic zone biome
   marine benthic biome                                                     
      marine neritic benthic zone biome                                                     
      marine bathyal zone biome                     
      marine abyssal zone biome                             
      marine hadal zone biome                             
      marine reef biome
         marine coral reef biome                                                        
      marine hydrothermal vent biome
         marine black smoker biome
         marine white smoker biome
         marine ultramafic hydrothermal vent biome
         marine basaltic hydrothermal vent biome                                
      marine cold seep biome
   epeiric sea biome 
   marginal sea biome 
   mediterranean sea biome 
   ocean biome 
   marine upwelling biome
```