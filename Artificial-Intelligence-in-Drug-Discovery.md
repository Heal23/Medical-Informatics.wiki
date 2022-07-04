# Pattern Discovery in Biological sequences
## The study of biological sequences is the study of the encoding of life
* The dogma is a framework for understanding the transfer of sequence information between information-carrying biopolymers, in the most common or general case, in living organisms.
* There are 3 major classes of such biopolymers: DNA and RNA (both nucleic acids), and protein.
* There are 3×3=9 conceivable direct transfers of information that can occur between these. The dogma classes these into 3 groups of 3: three general transfers (believed to occur normally in most cells), three special transfers (known to occur, but only under specific conditions in case of some viruses or in a laboratory), and three unknown transfers (believed never to occur).
* The general transfers describe the normal flow of biological information: DNA can be copied to DNA (DNA replication), DNA information can be transcribed into mRNA (transcription), and proteins can be synthesized using the information in mRNA as a template (translation).
* The special transfers describe: RNA being copied from RNA (RNA replication), DNA being synthesised using an RNA template (reverse transcription), and proteins being synthesised directly from a DNA template without the use of mRNA.
* The unknown transfers describe: a protein being copied from a protein, synthesis of RNA using the primary structure of a protein as a template, and DNA synthesis using the primary structure of a protein as a template - these are not thought to naturally occur.

### Natural occurrence of patterns in molecular biology and immunology
* Transcription factor binding
* Antibody-antigen binding

###  General definition of biological sequences
A biological sequence is a single, continuous molecule of nucleic acid or protein (chain of characters from a given alphabet (nucleotides, amino acids)).

### General definition of patterns or motifs in biological sequences

![image](https://user-images.githubusercontent.com/92038788/177055869-8a1d0a13-db5c-4e9c-b09e-310cc91753ac.png)

### Exploiting similarity among proteins for protein structure prediction
### Pattern discovery vs pattern matching
**Pattern discovery**: The algorithm is supposed to discover patterns that are unknown before investigating a dataset.
**Pattern matching**: In biology many consensus sequences are known and it is important to have tools that allow to find occurrences of known patterns in new sequences. This problem will be called pattern matching. Programs for pattern matching can be quite general, i.e. they get pattern as a part of input, or they can be built to recognize only one particular kind of pattern. In this case authors usually try to fine-tune the parameters of the system to get better sensitivity and specificity of the algorithm.

### Types of sequence patterns: 
####  deterministic patterns
Input to pattern discovery programs:
* several sequences that are thought to contain the pattern
* Σ is the alphabet of all possible characters occurring in the sequences, the cardinality of Σ is 4 for nucleotides and ≈20 for amino acids

Deterministic patterns:
* simple sequence of characters: TATAAAA (TATAbox consensus sequence)
+ additional features
* ambiguous characters (character corresponds to a subset of Σ). For example: R=[AG], Y=[CT], W=[AT], S=[GC], B=[CGT], D=[AGT], H=[ACT], V=[ACG], N=[ACGT].
* wild cards, which are characters that match any character of Σ
* flexible gap of variable length
* mismatches (substitutions, deletions, additions, as measured by Hamming or Levenshtein distance)

### Probabilistic patterns

![image](https://user-images.githubusercontent.com/92038788/177056085-e1e01dd8-2c36-4fbc-aa72-ce8a0fb92c04.png)

Most often the element in PWMs are calculated as log likelihoods. That is, the elements of a PPM are transformed using a background model b so that
 
* For PWM (log likelihoods), the score of a sequence can be calculated by adding (rather than multiplying) the relevant
values at each position in the PWM.
* The sequence score gives an indication of how different the sequence is from a random sequence. The score is 0 if the sequence has the same probability of being a functional site and of being a random site.
• The score is greater than 0 if it is more likely to be a functional site than a random site, and less than 0 if it is more likely to be a random site than a functional site. The sequence score can also be interpreted in a physical framework as the binding energy for that sequence.

### Information content

![image](https://user-images.githubusercontent.com/92038788/177056176-6fd1c30b-a3d8-4478-9493-4df45d91d8fd.png)

### Stochastic patterns
Stochastic models. All types of patterns discussed so far are explicit in a sense that the user can easily see important characteristics of the occurrences of a pattern. Sometimes it is advantageous to represent a pattern in a more implicit form, usually as some discrimination rule, which decides whether a given sequence is an occurrence of the modeled pattern or not. Such a discrimination rule can be based on some stochastic model, such as hidden Markov model (HMM), or can employ machine learning methods, for example neural nets.

###  Hidden Markov model: modeling the generation of patterns in biological sequences

![image](https://user-images.githubusercontent.com/92038788/177056244-d1e1b4b8-f17f-4810-a433-58a4b1c3c8b7.png)

###  Encoding/Representation of biological sequences

* Categorical data is defined as variables with a finite set of label values.
* Most machine learning algorithms require numerical input and output variables.

![image](https://user-images.githubusercontent.com/92038788/177056299-6d4e548d-a46b-4c75-b7e5-95bc867094ad.png)

* 1 - hot encoding
* N-Grams
* Physicochemical properties
* Embedding

### Key Learning points
*information flow from nucleic acids to protein sequences: central dogma of molecular biology
* examples for patterns in biological sequences: transcription factor binding, antibody-antigen binding
* difference between pattern discovery and pattern matching
* embedding, encoding
* why is pattern discovery important?: to infer biological function
* there are different kinds of patterns (deterministic, probabilistic, stochastic) and encodings (1-hot, kmers, etc..)

## Classical computational approaches for pattern discovery

The adaptive immune system is a flash drive that records all past and current immune events as patterns. The immune receptors are natural diagnostics and therapeutics. 
* Immune receptor analysis enables 
  * understanding of disease defence
  * vaccine design

* Machine learning enable the deciphering and prediction of immune receptors

### Pattern discovery: 
#### computation of sequence similarity

![image](https://user-images.githubusercontent.com/92038788/177056671-ae97c718-bc6b-4e5f-8427-7f9e2055f2f1.png)

![image](https://user-images.githubusercontent.com/92038788/177056684-c5ead246-410e-4846-ac02-7345b7ca5763.png)

#### Alignment 
* The functionality of a protein is highly dependent on its structure.
  * Changing a single amino acid in a protein may reduce its ability to carry out this function, or the mutation may even change the function that the protein carries out.
* The 20 amino acids translated by the genetic code can be categorised into groups with similar physicochemical properties.
  * Substituting an amino acid with another from the same category is more likely to have a smaller impact on the structure and function of a protein than replacement with an amino acid from a different category.
* Sequence alignment is a fundamental research method for modern biology. The most common sequence alignment for proteins is to look for similarity between different sequences in order to infer function or establish evolutionary relationships.
  * This helps researchers better understand the origin and function of genes through the nature of homology and conservation.

#### BLOSUM

### Pattern discovery using additional information to discover patterns

![image](https://user-images.githubusercontent.com/92038788/177056802-7574a834-0a68-4368-b761-7723548d0322.png)

### Summary section 2
* Deep Learning Basics
* Two main research avenues in immune repertoire analysis: repertoire-based machine learning and sequence-based machine learning
* Success in DL applied to biology
* Main pattern discovery approaches: distance-based measurements, alignment, machine learning
* Accuracy measurements
* Information content

## Attribution methods and generative modeling interpretable machine learning

![image](https://user-images.githubusercontent.com/92038788/177056935-867f2ea4-f236-4710-becb-3b37b17a0e31.png)

## Generalization of pattern search across sets of sequences

# Large Molecule Biotherapeutic Discovery

## Brief introduction to structure based engineering and concepts of affinity, stability, selectivity and therapeutic window.

Protein Engineering is the design of proteins with desired function by the substitution, addition and or deletion of amino acids.

There are two general strategies for proteins engineering (can work in combination)
* Rational Design
  * Computational analysis of antibodies
  * Empirical engineering of non antibody proteins
* Direct Evolution
  * Phage and yeast display

![image](https://user-images.githubusercontent.com/92038788/177170756-a5d7c86f-d2a4-453a-9d7b-13486dc3fde3.png)

### Developing clearly defined design goals

![image](https://user-images.githubusercontent.com/92038788/177170940-7979aba1-e960-440c-b6ea-2fb812bf9b49.png)

![image](https://user-images.githubusercontent.com/92038788/177171623-fb991706-f1b8-4313-8342-e6f0c69454c1.png)

### Absolute vs relative affinities
Prediction of absolute affinity (DG) for protein: protein interactions is difficult
* 9 scoring functions applied on more than protein: protein complexes
* Predict affinity of complex
* Many scoring functions performed poorly

Ranking of relative affinities (DDG) is easier

DDG Affinity = DG Mutant Affinity – DG WT Affinity

* More than 200 single point mutations for 7 antibody: antigen complexes
* Cancellation of errors (experimental and computational)

### Basic interaction types
Direct interaction
* Non-polar forces: VdW (Packing, dispersion/repulsion)
* Polar forces: electrostatics (columombic), hydrogen bonds
* Other (charge transfers, metal ions

Desolvation
* Non-polar groups (hydrophobic effect)
* Polar groups (reduction of polar interaction strength)
* Partial desolvation
* Bridging waters


### Polar interactions: 
* electrostatics
Coulomb's law: unlike charges attract, like charges repel

* Hydrogen bonds
Electrostatic in nature
  * 10x stronger than van der waals
  * Directional and orientational
  * Additive pairwise potential
 
Can take one of many forms
  * Explicitly using Lennard-Jones like
    potentials (12-10, 8-6)
  * Could be based on deviation from
    ideal H-bond geometry


