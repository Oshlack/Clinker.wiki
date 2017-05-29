<p align="center">
<img src="https://github.com/Oshlack/Clinker/blob/master/docs/logo.jpg" height=80/>  
</p>

# Welcome to Clinker!

Clinker is a bioinformatics pipeline that generates a superTranscriptome from popular fusion finder outputs (JAFFA, tophatFusion, SOAP, deFUSE, Pizzly, etc), that can be then be either viewed in genome viewers such as [IGV](http://software.broadinstitute.org/software/igv/) or through the included plotting feature developed with GViz.

## Background 

### Fusions
Genomic structural abnormalities, such as the translocation between and within chromosomes, is common in cancer and can result in the fusion of two genes which then function as an oncogenic driver. Such fusions are therefore indicative of cancers such as Chronic Myelogenous Leukaemia (CML), Acute Lymphoblastic Leukaemia (ALL) and Acute Myelogenous Leukaemia (AML), and are therefore a subject of keen interest.

Clinker visualises such fusions for simple, quick recognition of canonical or novel forms. Clinker allows the uses the to explore the potential oncogenic fusions in IGV as well as producing publication ready figures.

### superTranscriptwhat?
A [superTranscript](http://biorxiv.org/content/early/2016/09/27/077750) is a novel method for constructing a transcriptome and visualising a gene. Effectively one takes all the transcript products of a gene and flattens them into an ordered single linear representation of the transcriptome. The resulting visualisation is very effective for viewing splice junctions within a gene and is hence a great tool for viewing splicing between fused genes.

Clinker creates superTranscripts through combining the coding sequences of the two genes identified by fusion finders to form a superTranscriptome.

## Just show me what it does already!
Wow... Fine. Have a look at a BCR-ABL1 fusion. The purple line indicates the fusion splice junctions.

<p align="center">
<img src="https://github.com/Oshlack/Clinker/blob/master/docs/BCR_ABL1_example.jpg" />  
</p>


## How do I run this?
Run through the pipeline with our tutorials and generate your own BCR:ABL1 image.
Or visit the [running the pipeline](https://github.com/Oshlack/Clinker/wiki/Running-the-pipeline) page for a breakdown on how the various stages in the pipeline works.