# Synteny pipeline

Cactus-based pipeline for detection and visualization of synteny blocks via whole genome alignment (WGA) 

## Required software

1. Progressive cactus
2. HalToo

## Stages:

### I. Check input assemblies
To be sure that whole genome alignment (WGA) and hal-related tools will work, I recommend to check the scaffold ids in the input assemblies for special symbols (@, %$, |, and others) and remove them. NCBI and DNAzoo assemblies do not need such a verification.
Probably, it is an overcare, but both Cactus and halToolkit may inherit old code (up to ancient Kent binaries) and  may have issues with special symbols.    