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

Notes:

In the neritic zone the water column isn't deep enough not to be sun exposed [wiki ref](https://en.wikipedia.org/wiki/Neritic_zone) thus ENVO:neritic pelagic zone biome -> EBI:Neritic zone (69)

marine neritic benthic zone biome: comprises **sea floor** from the high tide mark to a continental shelf break.  

neritic pelagic zone biome: comprises the marine water column above a continental shelf.

Making the assumption from [wiki ref](https://en.wikipedia.org/wiki/Abyssal_plain) that most Abyssal plain samples are within an abyssal zone biome, hence: ENVO:marine abyssal zone biome -> EBI:Abyssal plane (1146)

Unfortunately I realized that the number filtering on the MGnify website is deceiving, it's not the number of samples run with all constraints it's just the total number. It looks like for pipeline 3.0 there arn't samples run at more detailed level or hierarchical annotation. I'll have to use pipeline version 2.0 (for the marine only data) and see which annotation terms I can actually get data for. 

Trying to retrieve data from the site again with the filters: metagenomic, the biomes, then pipeline 2.0, pipeline 3.0, then 4.0 (most missing):



```
Marine 1007, 1141
   Oceanic 630, 213, 204
      Abyssal plane 0, 0 
      Photic zone 344, 0, 0
      Sediment 26, 0 
      Benthic 0, 0 
      Aphotic zone 0, 0
      Oil-contaminated 0, 0
      Oil-contaminated sediments 0, 0
   Coastal 7, 28, 0
      Sediment 0, 3
   Sediment 0, 33, 2
   Intertidal zone 38, 10, 21
      Coral reef 17, 0, 0
      Oil-contaminated 0, 0
      Salt marsh 0, 0 
      Estuary 16, 0 
         Sediment 0, 0
      Sediment 0, 10
      Mangrove swamp 0, 0
      Microbialites 0, 0
   Hydrothermal vents 61, 595, 0
      Sediment 15, 0
      Diffuse flow 0, 110
      Microbial mats 0, 21 
   Cold seeps 0, 0, 0
      Sediment 0, 0
   Marginal Sea 0, 0, 0
   Oil-contaminated sediment 0, 3
   Pelagic 0, 0, 0
   Neritic zone 0, 0, 0

```

I had tried version 2 of the pipeline as photic zone had the most, but trying version 3 as second column. Pipeline 4.0 only has 733 marine total so probably less 3rd column. Pipeline 4.1 oceanic 0, prob skip 4.1 only 101 results for all marine. 

Hence I think I will only take results from pipeline 2 as follows: 

```
Marine 1007
   Oceanic 630
      Photic zone 344
      Sediment 26
   Coastal 7
   Intertidal zone 38
      Coral reef 17
      Estuary 16
   Hydrothermal vents 61
      Sediment 15

```