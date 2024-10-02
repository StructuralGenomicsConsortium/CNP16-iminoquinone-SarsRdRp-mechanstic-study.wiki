RA-0001351 has been identified as a potent compound against SARS-CoV-2 Nsp12 (RdRp), though it also shows significant reactivity with [Glutathione](https://en.wikipedia.org/wiki/Glutathione) (GSH). To understand the compound's mechanism of action and guide further analogue development, this study was conducted to find out the site of molecule that protein (SARS-COV-2 Nsp12 (RdRp))/GSH reacts with. Since RA-0001351 is very reactive against GSH, it was hypothesized that it reacts with cysteine in RdRp. Therefore, we need a proxy for the reactive SH groups. The question of which reagent to use was discussed in [Issue 1](https://github.com/StructuralGenomicsConsortium/CNP16-iminoquinone-SarsRdRp-mechanstic-study/issues/1), and we decided to use N-acetyl cysteine methyl ester as the proxy.

It is hypothesized that the protein or GSH may modify RA-0001351 at either the iminoquinone ring or the nitrogen atom (**Scheme 1**).

**Scheme 1:**
![image](https://github.com/user-attachments/assets/cbd8bd2c-0b87-4c7f-97b6-164492d16ee3)


The initial hit RA-0001351 has been synthesized (details in [Issue 2](https://github.com/StructuralGenomicsConsortium/CNP16-iminoquinone-SarsRdRp-mechanstic-study/issues/2)). 

Efforts have been made to try to synthesize cysteine adducts (first attempt also described in [Issue 2](https://github.com/StructuralGenomicsConsortium/CNP16-iminoquinone-SarsRdRp-mechanstic-study/issues/2)). An attempt was made to follow the reaction of N-acetyl cysteine with the initial hit RA-0001351 in buffer (conditions mimicking the relevant biochemical assays are described in [Issue 3](https://github.com/StructuralGenomicsConsortium/CNP16-iminoquinone-SarsRdRp-mechanstic-study/issues/3)) using NMR, but this proved not possible due to the poor solubility of RA-0001351 under the aqueous conditions used (see [Issue 4](https://github.com/StructuralGenomicsConsortium/CNP16-iminoquinone-SarsRdRp-mechanstic-study/issues/4)). A more detailed description of an attempt to carry out the reaction (using N-acetyl cysteine methyl ester) and isolate the adducts (as well as monitor by NMR spectroscopy) was described in [Issue 5](https://github.com/StructuralGenomicsConsortium/CNP16-iminoquinone-SarsRdRp-mechanstic-study/issues/5): A protected-cysteine-RA-0001351 [adduct](https://github.com/StructuralGenomicsConsortium/CNP16-iminoquinone-SarsRdRp-mechanstic-study/issues/9) was synthesized and characterized using LCMS, 1H NMR as **adduct C**; but it's C13 NMR missing signals (issue 5 comment 3).

The reaction of RA-0001351 with the protected cysteine was conducted using a buffer identical to that used in the gel-based assay (see [issue 3](https://github.com/StructuralGenomicsConsortium/CNP16-iminoquinone-SarsRdRp-mechanstic-study/issues/3) excluding 0.01% Triton X-100, due to availability) to confirm the formation of the synthesized adduct under these conditions. Initially, the reaction yielded only a trace signal of the adduct. However, after multiple attempts and troubleshooting, it was determined that RA-0001351 has low solubility in the buffer. Subsequently, increasing the amount of DMSO to solubilize RA-0001351 resulted in a significant signal of the adduct being successfully observed using LC-MS (see [issue 7](https://github.com/StructuralGenomicsConsortium/CNP16-iminoquinone-SarsRdRp-mechanstic-study/issues/7)).

To provide additional evidence to show that sulfur binds to nitrogen in the adduct, two proxies, 4-nitrophenol and 4-bromophenol, were used as substrates to react with RA-0001351, resulting in the synthesis of the corresponding adducts. Both of the corresponding adducts were crystallized and the desired structure was confirmed by the National Crystallography Service (NCS) (**Figure 1**).

**Figure 1:**

![image](https://github.com/user-attachments/assets/9c9689f9-db31-4eb1-8228-ab03645cb71d)![image](https://github.com/user-attachments/assets/3b53a967-680c-4f39-abcb-061800118af8)




(To be added, computational analysis of the reaction)

However, it was later confirmed (through trypsin digestion) that serine is the reactive amino acid in the protein rather than cysteine. To investigate whether a serine/oxygen nucleophile can form an adduct and whether the reaction follows the same pattern, a study using N-acetyl serine methyl ester/oxygen nucleophiles as proxys is currently ongoing