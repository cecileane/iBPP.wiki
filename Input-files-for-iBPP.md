iBPP requires 4 input files:
- Control file (same format as BPP)
- Sequence file (same format as BPP)
- Imap file (same format as BPP)
- Trait file


## iBPP Control file

This is an example of a control file for iBPP. You can also find it in the `example` folder as [5s.analysis.ctl](https://github.com/cecileane/iBPP/blob/master/examples/5s.analysis.ctl):

```
* example file to analyze data: genes and traits   *
* run at the command line:  ibpp 5s.trait.bpp.ctl  *

          seed = 1234     * change this to positive integer to fix the seed, or to -1 for a random seed

       seqfile = 5s.sequences.txt
      Imapfile = 5s.Imap.txt
     traitfile = 5s.morph.txt
       outfile = out.txt
      mcmcfile = mcmc.txt

* speciesdelimitation = 0 * fixed species tree
* speciesdelimitation = 1 0 5    * speciesdelimitation algorithm0 and finetune(e)
* speciesdelimitation = 1 1 2 1  * speciesdelimitation algorithm1 finetune (a m)
  speciesdelimitation = 1 1 2 1 0 1
* speciesdelimitation=1, algorithm=1, finetune (a m) = 2,1, diagnosis=0 (no), 
* startwithroot=1, i.e. the starting tree has to have speciation at the root

  uniformrootedtrees = 1         * 0 means uniform labeled histories
  species&tree = 5  A  B  C  D  E
                    3  1  2  1  1
                  (((A, B), C), (D, E));
* compare to tree for simulation, where we need to specify 
* population sizes (like #0.002) and branch lengths (like :0.005):
* (((A #0.002, B) : 0.005 #.002, C #0.002) : 0.01 #.002, (D, E) :.015 #.002) : 0.02 #0.002;

*      usedata = 0    * 0: no data (prior); 1:seq & trait like
    useseqdata = 1    * 0: no seq data;     1:seq like
  usetraitdata = 1    * 0: no trait data;   1:trait like
         nloci = 5    * number of data sets in seqfile
       ntraits = 2    * number of trait variables
         nindT = 9    * total # individuals for which trait data is available
** required only if it differs from the number of individuals with genetic data

     cleandata = 0    * remove sites with ambiguity data? (1:yes, 0:no)

    thetaprior = 2 2000    # gamma(a, b) for theta
      tauprior = 2 20000 1  # gamma(a, b) for root tau & Dirichlet(a) for other tau's
           nu0 = 0         # parameters for prior on traits
        kappa0 = 0         # nu0=0 and kappa0=0 for non-informative prior

*      heredity = 0 4 4   # (0: No variation, 1: estimate, 2: from file) & a_gamma b_gamma (if 1)
*     locusrate = 0 2.0   # (0: No variation, 1: estimate, 2: from file) & a_Dirichlet (if 1)
* sequenceerror = 0 0 0 0 0 : 0.05 1   # sequencing errors: gamma(a, b) prior

      finetune = 0: 2 0.0002 0.001 0.03 0.1 0.005 1.0 .1
      # auto (0 or 1): finetune for GBtj, GBspr, theta, tau, mix, locusrate, seqerr, traitHsq
*     finetune = 1: .01 .01 .01 .01 .01 .01 .01 .01 .01

         print = 1
        burnin = 5 # 5000
      sampfreq = 2
       nsample = 50 # 50000


*** Note: Make your window wider (144 columns) before running the program.
```

Note that this is a toy run with only 5 iterations in burnin and 50 iterations in the chain. Make sure to change these numbers to something much larger for your analysis.

Also note that we are fixing the seed (seed=1234) to obtain the same results. You can leave the seed as -1 and it will be chosen internally (and saved into the `SeedUsed` output file).

The only different lines from the BPP control file are:
- `traitfile = 5s.morph.txt` which is the name of the trait file
- `useseqdata = 1` which means that the model will use sequence data (0 if not)
- `usetraitdata = 1` which means that the model will use trait data (0 if not)
- `ntraits = 2` which are the number of morphological traits in the trait file
- `nu0 = 0` which is the prior parameter for the trait variance
- `kappa0 = 0` which is the prior parameter for the mean given sigma

Note that we do not specify the hyperparameters for `mu0` or `sigma0`. This is because the traits are standardized, so these hyperparameters are chosen internally as `mu0=0` and `sigma0=1`.

## Sequence file

The sequence file follows the same format as in BPP (see BPP documentation for more details).

This is an reduced example of the sequence file for iBPP. You can also find it in the `example` folder as [5s.sequences.txt](https://github.com/cecileane/iBPP/blob/master/examples/5s.sequences.txt):

```
     8    1000 

A3^3                              TTAACACTGC AAACTGACGG TCGGAAAAGT TTCTATGGTG TAGTGGGGGC CTTAGGTTCT TTCTTCTCCT ATTCGTACGT CGGAGATAGT 
A1^1                              TTAACACTGC AAACTGACGG TCGGAAAAGT TTCTATGGTG TAGTGGGGGC CTTAGGTTCT TTCTTCTCCT ATTCGTACGT CGGAGATAGT 
A2^2                              TTAACACTGC AAACTGACGG TCGGAAAAGT TTCTATGGTG TAGTGGGGGC CTTAGGTTCT TTCTTCTCCT ATTCGTACGT CGGAGATAGT  
B^4                               TTAACACTGT AAACTGACGG TCGGAAAAGT TTCTATGGTG TAGTGGGGGC CTTAGGTTCT TTCTTCTCCT GTTCGTACGT CGGAGATAGT 
C1^5                              TTAACACTGC AAACTGACGG TCGGAAAAGT TTCTATGGTG TAGTGGGGGC CTTAGGTTCT TTCTTCTCCT ATTCGTACGT CGGAGATAGT 
C2^6                              TTAACACTGC AAACTGACGG TCGGAAAAGT TTCTATGGTG TAGTGGGGGC CTTAGGTTCT TTCTTCTCCT ATTCGTACGT CGGAGATAGT 
D^7                               CTAACACTTC AAACTGACGG TCGGAAAAGT TTCTATGGTG TAGTGGGGGC CTTGGGTTCT TTCTTCTCCT ATTCGTACGT CGGAGATAGT 
E^8                               TTAACACTTC AAACTGACGG TCGGAAAAGT TTCTATGGTG TAGTGGGGGC CTTGGGCTCT TTCTTCTCCT ATTCGTACGT CGGAGATAGT  


     6    1000 

A1^1                              ACCTGGTTTA GGAATGATTG CTACCGATAA ATCGCTTCGA TTGCCTCTCG AGTTCGGCCT AATCCCTAGG ATTTGAAACC TACCCTGCTT 
A2^2                              ACCTGGTTTA GGAATGATTG CTACCGATAA ATCGCTTCGA TTGCCTCTCG AGTTCGGCCT AATCCCTAGG ATTTGAAACC TACCCTGCTT 
A3^3                              ACCTGGTTTA GGAATGATTG CTACCGATAG ATCGCTTCGA TTGCCTCTCG AGTTCGGCCT AATCCCTAGG ATTTGAAACC TACCCTGCTT  
C1^5                              ACCTGGTTTA GGAATGATTG CTACCGATAA ATCGCTTCGA TTGCTTCTCG AGTTCGGCCT AATCCCTAGG ATTTGAAACC TACCATGCTT 
D^7                               ACCTGGTTTA GGAATGATTG CTACCGATAA ATCGCTTCGA TTGCCTCTCG AGTTCGGCCT AATCCCTAGG ATTTGAAACC TACCATGCTT 
E^8                               ACCTGGTTTA GGAATGATTG CTACCGATAA ATCGCTTCGA TTGCCTCTCG AGTTCGGCCT AATCCCTAGG ATTTGAAACC TACCATGCTT
```

## Imap file

The Imap file follows the same format as in BPP (see BPP documentation for more details).

This is an example of the Imap file for iBPP. You can also find it in the `example` folder as [5s.Imap.txt](https://github.com/cecileane/iBPP/blob/master/examples/5s.Imap.txt):

```
1 A
2 A
3 A
4 B
5 C
6 C
7 D
8 E

//end of file

individual  species
   1           A
   2           A
  ...

This file maps individual IDs (1, 2, ...) to "species" names on the species guide tree.  
The individual IDs are specified at the end of each sequence in the sequence alignment file.  The species names are used in the species tree specified in the control file
```

## Trait file

The trait file is not required by the original BPP which only uses genetic data. 

This is an example of the trait file for iBPP. You can also find it in the `example` folder as [5s.morph.txt](https://github.com/cecileane/iBPP/blob/master/examples/5s.morph.txt):

```
Indiv Population Rego SVL fdas
1 A  36680 45 1
2 A  39720 44 NA
3 A  42347 44 NA 
4 B 135127 48 NA
5 C  25340 41 NA
6 C  49257 40 NA
7 D  57428 38 NA
8 E  58527 34 NA
9 E  NA    33 NA 


//end of file

The first column should give the individual IDs.
At this point they do not need to be the same individual IDs
as those in the sequence file. 
The column name should be Individual or some abbreviation of it.

The second column should give the assignment of individuals to species.
Its name should be Population, Species, or Clade.

Any other column should provide numerical values. 
Column names should be provided and all be different.
```