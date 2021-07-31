# Running iBPP

Running iBPP is as simple as typing the following commands in the terminal:
```
cd examples
ibpp 5s.analysis.ctl 
```

Information will be printed to the screen:

```
$ ibpp 5s.analysis.ctl 
iBPP v2.1.3 (BPPv2.1 May 2011) integrated with traits, January 2017

Copyright (C) 2014-2017 C. Solis-Lemus and C. Ane, based on Z. Yang's BP&P.

    This program is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.

    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details.

    You should have received a copy of the GNU General Public License
    along with this program.  If not, see <http://www.gnu.org/licenses/>.
rj algorithm 1: new theta from G(a=2.00, m=1.00)
5 species:  A (3) B (1) C (2) D (1) E (1)
(((A, B), C), (D, E));

pop by pop table showing node numbers in species tree

                      1  2  3  4  5  6  7  8  9
species  1 A          1  0  0  0  0  1  1  1  0
species  2 B          0  0  0  0  0  1  1  1  0
species  3 C          0  0  1  0  0  1  1  0  0
species  4 D          0  0  0  0  0  1  0  0  1
species  5 E          0  0  0  0  0  1  0  0  1
species  6 ABCDE      0  0  0  0  0  1  0  0  0
species  7 ABC        0  0  0  0  0  1  1  0  0
species  8 AB         0  0  0  0  0  1  1  1  0
species  9 DE         0  0  0  0  0  1  0  0  1

6 theta parameters (populations) in the order:  1 (A)  3 (C)  8 (AB)  7 (ABC)  9 (DE)  6 (ABCDE)
4 species divergence times in the order:  6 (ABCDE)  7 (ABC)  8 (AB)  9 (DE)

prior weight on phenotypic trait variance nu_0 = 0.00
                  (hypothetical # prior observations)

prior weight on phenotypic trait mean kappa_0 = 0.00
                  (hypothetical # prior observations)

Reading Individual-Species map (Imap) from 5s.Imap.txt
Individual -> Species map:  1 1 1 2 3 3 4 5

Reading sequence data..  5 loci
locus  1:  8 sequences ( 3 1 2 1 1 )    14 patterns, clean
locus  2:  6 sequences ( 3 0 1 1 1 )    10 patterns, clean
locus  3:  4 sequences ( 1 1 1 0 1 )     6 patterns, clean
locus  4:  8 sequences ( 3 1 2 1 1 )    12 patterns, clean
locus  5:  8 sequences ( 3 1 2 1 1 )    10 patterns, clean

Reading Trait data from 5s.morph.txt... 9 individuals and 2 variables.

Trait sample size, mean (across populations) and standard deviation from that mean: 
         Rego      SVL
n           8        9
mean    65593   40.867
sd      35626   5.0698

Number of non-missing values:
Sp.  Rego  SVL
A       3    3
B       1    1
C       2    2
D       1    1
E       1    2

20480 bytes for conP, 4536 bytes for gene trees.


5 generations for burnin, sampling every 2 generations, collecting 50 samples
Approximating posterior, using sequence and trait data
(Settings: cleandata=1 print=1 saveconP=1 moveinnode=1)

prior theta ~ G(2.000, 2000.000)
prior tau   ~ G(2.000, 20000.000)

Starting MCMC... 

Starting species tree = 1111
node  1 A                    theta =  0.000616  tau =         0
node  2 B                    theta = -1.000000  tau =         0
node  3 C                    theta =  0.001108  tau =         0
node  4 D                    theta = -1.000000  tau =         0
node  5 E                    theta = -1.000000  tau =         0
node  6 ABCDE                theta =  0.001251  tau = 9.59436e-05
node  7 ABC                  theta =  0.000772  tau = 7.77102e-05
node  8 AB                   theta =  0.000678  tau = 4.33418e-05
node  9 DE                   theta =  0.000791  tau = 2.79278e-05

Initial parameters, np = 12 (gene trees generated from the prior):
  0.00062  0.00111  0.00068  0.00077  0.00079  0.00125  0.00010  0.00008  0.00004  0.00003  0.78406  0.73372
lnL0 =  -11724.098
Trait partial log-likelihood: -12.3275
	Partial loglik, trait 1:  -7.1391
	Partial loglik, trait 2:  -5.1883
  0% 0.45 0.26 0.40 0.60 0.20 0.70  12 0.0000 1111  0.00053 -10060.07 -10.68  0:00
  5% 0.30 0.23 0.60 0.30 0.80 0.80  12 0.0000 1111  0.00055 -9773.46 -9.01  0:00
 10% 0.29 0.29 0.53 0.42 0.60 0.80  12 0.0000 1111  0.00058 -9651.94 -8.90  0:00
 15% 0.27 0.32 0.57 0.48 0.67 0.70  12 0.0000 1111  0.00067 -9534.01 -9.21  0:00
 20% 0.28 0.33 0.56 0.46 0.55 0.65  12 0.0000 1111  0.00080 -9501.35 -8.57  0:00
 25% 0.26 0.35 0.57 0.48 0.60 0.60  12 0.0000 1111  0.00083 -9453.65 -8.77  0:00
 30% 0.27 0.36 0.59 0.47 0.60 0.58  12 0.0000 1111  0.00084 -9430.19 -8.88  0:00
 35% 0.27 0.38 0.61 0.48 0.54 0.61  12 0.0000 1111  0.00081 -9423.75 -9.52  0:00
 40% 0.26 0.39 0.60 0.46 0.55 0.61  12 0.0000 1111  0.00077 -9423.64 -8.71  0:00
 45% 0.26 0.40 0.59 0.46 0.53 0.58  12 0.0000 1111  0.00085 -9421.85 -8.98  0:00
 50% 0.27 0.40 0.57 0.45 0.56 0.60  12 0.0000 1111  0.00090 -9419.60 -9.92  0:00
 55% 0.26 0.41 0.58 0.44 0.53 0.61  12 0.0000 1111  0.00088 -9419.13 -9.72  0:00
 60% 0.26 0.41 0.59 0.42 0.52 0.62  12 0.0000 1111  0.00092 -9419.57 -12.98  0:00
 65% 0.26 0.41 0.59 0.41 0.51 0.65  12 0.0000 1111  0.00094 -9426.40 -13.61  0:00
 70% 0.26 0.42 0.58 0.39 0.53 0.66  11 0.0143 1110  0.00092 -9425.02 -13.39  0:00
 75% 0.26 0.42 0.58 0.39 0.52 0.69  12 0.0267 1111  0.00093 -9418.81 -11.86  0:00
 80% 0.26 0.42 0.59 0.38 0.50 0.68  12 0.0250 1111  0.00093 -9426.59 -9.75  0:00
 85% 0.26 0.43 0.59 0.37 0.49 0.67  12 0.0235 1111  0.00095 -9418.38 -9.86  0:00
 90% 0.27 0.43 0.59 0.37 0.49 0.67  12 0.0222 1111  0.00096 -9419.87 -10.25  0:00
 95% 0.27 0.43 0.59 0.37 0.51 0.67  12 0.0211 1111  0.00096 -9425.66 -10.83  0:00
100% 0.27 0.43 0.59 0.38 0.49 0.67  12 0.0200 1111  0.00094 -9430.93 -10.53  0:00

Time used:  0:00
PrSplit = 0.500000
rj algorithm 1: new theta from G(a=2.00, m=1.00)

Tree frequencies (Ancestral nodes in order:   6 ABCDE  7 ABC  8 AB  9 DE)
   14  1110        1  0.010000
   15  1111       99  0.990000

Guide tree with posterior probability for presence of nodes
(((A, B)'#1.00000', C)'#1.00000', (D, E)'#0.99000')'#1.00000';

Summarizing parameters for the MAP tree 1111

50 records, 17 variables
   Collecting min, max, and mean      0:00
   Collecting median, percentiles
```

For the MCMC, the software prints:
```
 0% 0.45 0.26 0.40 0.60 0.20 0.70  12 0.0000 1111  0.00053 -10060.07 -10.68  0:00
  5% 0.30 0.23 0.60 0.30 0.80 0.80  12 0.0000 1111  0.00055 -9773.46 -9.01  0:00
 10% 0.29 0.29 0.53 0.42 0.60 0.80  12 0.0000 1111  0.00058 -9651.94 -8.90  0:00
 15% 0.27 0.32 0.57 0.48 0.67 0.70  12 0.0000 1111  0.00067 -9534.01 -9.21  0:00
```
which (as in BPP) denotes the percentage process indicator (negative values for burnin), followed by the acceptance proportions for the MCMC moves and by the some information on the runs: number of parameters (12), acceptance proportion for the rjMCMC move (0.000), current tree (1111), loglik.

Just as in BPP, you want to adjust the finetune variables in the control file so that the acceptance proportions lie in the interval (0.15,0.7) with optimal acceptance proportions around 0.3. The acceptance proportions are in the same order as in the control file: five variables described in [Rannala and Yang (2003)](https://pubmed.ncbi.nlm.nih.gov/12930768/): `GBtj, GBspr, theta, tau, mix`, plus the 6th for `traitHsq`. 

If acceptance proportions are too small (less than 0.10), decrease the finetune parameter. If the acceptance proportion is too large (greater than 0.80), increase the finetune parameter.

At the end, we find the summarizing information from the rjMCMC:
- Tree frequencies (note the order of the ancestral nodes)
- Guide tree with posterior probability for presence of nodes
- MAP tree

At the end of the run, the software will summarize the parameters on the MAP tree, but this is not presented on the information printed to screen (see output files below).


# Output files for iBPP

iBPP produces four output files:
- Outfile (named `out.txt` in the control file)
- MCMC file (named `mcmc.txt` in the control file)
- Temporary MCMC file (named as the MCMC file with `.tmp`: `mcmc.txt.tmp`)
- `SeedUsed` which saves the seed that was used for the analysis

## Outfile out.txt

The file begins with a summary of the sequence file (just as BPP does), and then summary of the trait file: mean, variance and standarized trait data (with mean=0 and sd=1).

Then, it presents the same table printed to screen of the tree frequencies (where we can identify the MAP tree) and the guide tree with the posterior probabilities for presence of nodes.

Finally, we get a table that summarizes the posterior of parameters under the MAP tree (in this case, 1110):

```
Summarizing the posterior of parameters under the MAP tree 1111


          theta_A   theta_C   theta_AB   theta_ABC   theta_DE   theta_ABCDE   tau_ABCDE   tau_ABC   tau_AB   tau_DE   h2_Rego   h2_SVL   lnL   logLik_traits
mean      0.000901  0.000892  0.000915  0.001362  0.001792  0.016220  0.000449  0.000429  0.000359  0.000325  0.557192  0.912929 -9483.052220 -10.045100
median    0.000975  0.000713  0.000882  0.001225  0.001497  0.017104  0.000514  0.000489  0.000417  0.000380  0.716206  0.963815 -9424.475500 -9.437000
S.D.      0.000422  0.000638  0.000495  0.000830  0.001222  0.005435  0.000145  0.000145  0.000146  0.000154  0.308952  0.110390 134.934375  1.602621
min       0.000168  0.000162  0.000022  0.000077  0.000431  0.003041  0.000114  0.000096  0.000068  0.000018  0.042984  0.535157 -9982.105000 -13.900000
max       0.001835  0.002661  0.002013  0.003669  0.004952  0.023742  0.000605  0.000593  0.000591  0.000593  0.969166  0.995302 -9416.712000 -8.062000
2.5%      0.000253  0.000183  0.000297  0.000262  0.000439  0.003041  0.000114  0.000111  0.000068  0.000051  0.067659  0.624557 -9949.094000 -13.600000
97.5%     0.001832  0.002530  0.001946  0.003045  0.004722  0.023429  0.000580  0.000576  0.000543  0.000545  0.938508  0.992085 -9416.902000 -8.241000
ESS*          30.3      14.6      36.4      26.9      12.2       4.4       1.3       1.3       4.4       3.4       1.3       7.5       1.8       4.9
```

- `Theta` corresponds to the population size at each node
- `Tau` corresponds to the divergence time at each node
- `h2` corresponds to the phylogenetic signal (lambda) for each trait

It is important to pay attention to the effective sample size (ESS) per parameter.

## MCMCfile mcmc.txt

The MCMC file shows the sampled values of parameters at every generation of the rjMCMC. The second column `np` corresponds to the number of parameters (which varies because the tree is changing).

```
// header below: relevant parameters in the initial species tree before burnin.
// for trees sampled later, the list of relevant theta and tau values may differ.
Gen     np      tree    theta_A theta_C theta_AB        theta_ABC       theta_DE        theta_ABCDE     tau_ABCDE       tau_ABC tau_AB  tau_DE  h2_Rego h2_SVL  lnL     logLik_traits
1       12       1111   0.000627        0.000896        0.000392        0.000476        0.001669        0.003041        0.000114        0.000111        0.000068        0.000018        0.935457        0.917390        -9982.105       -9.371
2       12       1111   0.000483        0.000896        0.000406        0.001783        0.000624        0.003041        0.000114        0.000096        0.000068        0.000091        0.935457        0.992085        -9949.094       -9.020
4       12       1111   0.000168        0.000671        0.001166        0.001710        0.000476        0.003806        0.000142        0.000137        0.000085        0.000114        0.783540        0.965441        -9817.620       -9.251
6       12       1111   0.000935        0.001437        0.000557        0.000711        0.000732        0.005387        0.000154        0.000142        0.000093        0.000051        0.732517        0.970713        -9769.222       -9.104
8       12       1111   0.000378        0.000639        0.000429        0.000797        0.000821        0.008663        0.000173        0.000129        0.000104        0.000131        0.803100        0.972085        -9708.829       -9.237
10      12       1111   0.000408        0.000691        0.000539        0.000862        0.000538        0.006646        0.000187        0.000178        0.000123        0.000154        0.917140        0.953382        -9651.937       -8.903
```