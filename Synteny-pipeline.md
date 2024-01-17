# Synteny pipeline

Cactus-based pipeline for detection and visualization of synteny blocks via whole genome alignment (WGA) 

## Required software (might be incomplete)
| Tools | Source | Description | Comment |
|-----| --- | --- | --- |
| Windowmasker | conda | | part of blast package |
| TRF | conda |||
| RepeatMasker |||
| Progressive Cactus| | | docker-based installation preffered |
| HalToolkit| conda | | |
| MAVR | conda |||
| MACE | conda |||
| Chromodotter | conda|||

## Stages:

### I. Check input assemblies
To be sure that whole genome alignment (WGA) and hal-related tools will work, I recommend to check the scaffold ids in the input assemblies for special symbols (@, %$, |, and others) and remove them. NCBI and DNAzoo assemblies do not need such a verification.
Probably, it is an overcare, but both Cactus and halToolkit may inherit old code (up to ancient Kent binaries) and  may have issues with special symbols.

### II. Mask the assemblies
Absolute minima is Windowmasker + TRF, but adding RepeatMasker is highly recommended too.

MAVR package has a script which runs all three tools, converts and combines output of all three into gff and produces masked assembly.

Usage:
```

```
*Running time* : for usual mammalian genome (2.5 Gbp) - 8-24 hours per genome  
