Using computer coding programs, a genome sequence will be randomly generated. This genome will then be translated to its complimentary amino acid sequences, and either abbreviated into their single-letter form to create words, or into a graphical representation of the peptide chains.

## DETAILED DESCRIPTION  
### Primary Stage: Base Program design
Three variables will be set in Processing to assign a sequence of Codon Nucleic Acid residues: Adenine(A), Guanine(G), Uracil(U)/Thymine(T), and Cytosine(C). This program will write a random dummy genome to test further stages. This genome will be written to a text or pdf format file, to create a library for a Python code. Another possibility is to have the same Processing code translate the amino acid described by the 3-codon structure, and record the single-letter abbreviation to a text or pdf format file. This sequence could create words using 21 of the 26 letters of the alphabet, and "stop" sequences as 'spaces,' in order to write words, sentences, or maybe paragraphs.

### Screenshots:

![Second Build, 3th Iteration](https://pbs.twimg.com/media/DRirQYUUQAEsMcD.jpg:large)
##### After the Genome is generated, a "Ribosome" body translates the codon triplets into their respective Amino Acids. The codon "ATG" is a common start sequence, that produces Methionine as the first.

![Second Build, 3th Iteration](https://pbs.twimg.com/media/DRi053oVQAAse1u.jpg:large)
##### Added non-white background to simulate a water-rich cytoplasmic environment. Boundaries for movement of the Methionine head are just out of the setup screen, but not infinite. This gives a slight microscope feel, as the protein goes in and out of the view finder.
![Second Build, 3th Iteration](https://pbs.twimg.com/media/DRi2fwcVAAAJD7Z.jpg:large)
##### If there is a VERY long Primary Sequence (one dimension chain) of amino acids, then the  sequence "folds" into a make-shift Secondary Structure. This program however, does not follow the natural rules for folding, because of limits in collision detection.

![Second Build, 3th Iteration](https://pbs.twimg.com/media/DRjBHQSVwAAtIJa.jpg:large)
##### The console keeps track of the weight of the molecule. This is based on the nominal weights of residues as well as the 'book ending' water molecule. Clicking in the graphic allows the user to save the Codon sequence, and the final totaled molecular weight.

![Second Build, 5th Iteration](https://pbs.twimg.com/media/DRjntDXVwAAHlgX.jpg:large)
##### Added alpha values to residue colors, as well as a second class array to create background organelles, giving the sense of depth.

### Stretch Goal Stage:
Once the single-letter abbreviations are written there are multiple ways to refined them further. 
* A processing program to draw the chain of peptides from a library of shapes based on the functional residues.
* A python program could read and spell-check the words to form a semi-coherent English phrase or poem. It most likely won't make any grammatical sense.

## TECHNICAL NEEDS  
This project used Processing and Microsoft Paint features:
* Example code Topics>Interaction>Follow3 was modified to fit the desired biological design. The code allows for a group of segments to be dragged by a leading object. Like with a real objects, pieces of the chain stay in place until the slack is sufficiently pulled. In this case, the lead node travels far enough to 'Pull Amino acids out of the Ribosome.' 
* Array codes were used to increase the length of 'chain' shapes. The length of the code is randomly determined by the parameters of the stop codon function. A While loop was used, with the stop codon triggering the loop's stop as well.
* Arrays were also used to generate codons with equal probability, but If/Else blocks were uses for generating events with non-equal probabilities.
* Some photos of both Cellular pieces as well as Lewis-Structures of molecules were retrieved from Google Image search and modified using MS Paint. Not all images were used in the final iteration.
* A keyPressed() function was added to toggle the display of the organelle images in the background.
* Comments are in the code to try to explain the functions of adjacent code.
* This code can easily be modified to show a long segmented animal such as a worm or snake. This is done by replacing the first codon with a head, and stop codon with a tail. 
* A createWriter function was able to generate two text files with data. The text file GenomeTEST was formatted to be read by a BufferedReader function, but the createReader didn't translate the text file into working graphic objects as intended.

## WHY?  
DNA/RNA are the basis for life as we know it. Genome sequences code for the different traits in organisms living (like humans and rabbits) and non-living(like viruses and organelles). While a codon on a chromosome may code for which muscles are used in a heartbeat, who is to say that the heartbeat doesn't have its own word. Abstractly People attach onomatopoeia words to sounds. Additionally, people are able to create proteins in a lab by binding peptide chains to each other. This does not necessarily give life to an active protein. For a protein to be functional, it must "fold" into secondary, tertiary, and quaternary structures that give it proper surface area for active-sites. This project gives 'art' and chance to imitate 'life' by 'folding' the protein into a conceptual media.

## INSPIRATION IMAGES  

![](http://resumesections.net/wp-content/uploads/2017/06/codon-amino-acid-chart-dna-codon-chart.jpg)

A chart for codon sequencing. The first Nucleic Acid starts in the middle, and depending on the second and third nucleotides, the outer most amino acid is expressed.

![](http://www.compoundchem.com/wp-content/uploads/2014/09/20-Common-Amino-Acids-v3.png)

A chart for the 20 Amino Acids used in protein synthesis. Assigns the Amino Acids by color based on properties such as codon and use.

![](http://www.sopformatsample.com/wp-content/uploads/2017/02/amino-acid-chart-2000px-amino_acids-svg.png)

A chart that includes a 21st Amino Acid: Selenocysteine(U) as well as the bonding-dissociation potentials(pKa)

![](http://db-mml.sjtu.edu.cn/SecReT6/images/fna_format.gif) 

The genome for a species of E.Coli bacteria.

![](http://3.bp.blogspot.com/-WMDKz54WFG0/UQDBy8b_L-I/AAAAAAAAAKs/EP6G73F9msQ/s1600/Organelles+of+the+cell.jpg)

A source image for some background objects. 

![](https://pbs.twimg.com/media/DRjGTBMVoAEuM6U.jpg)

Fun glitch with the rotate function, that shoots all the aminos acid residues randomly around, until 'caught' by the methionine.

Note: Life isn't perfect and the code herein. may not always translate to amino acids. A majority of human genes do not code for known proteins.

![Antman was left out](https://lumiere-a.akamaihd.net/v1/images/usa_avengers_chi_antman_n_5b0fb672.png?region=0%2C0%2C300%2C300)

Update 12/7/2017: Processing to call images of standard amino acid residues. 

Update 12/15/2017: Instead of png-images, segments of the primary-chain are circles of varying properties.

Update 12/17/2017: Using createWriter() function I was able to record the nucleotide sequence to a text-file.

Update 12/18/2017: Using createReader() and modification for input from previously generated text-file[Broken].

Update 12/20/2017: Update screenshots on page.