# Step-by-step contribution guideline

## What is in this document?
1. [Preparing the metadata](#preparing-the-metadata)
2. [Modelling the assay into the spreadsheet](#modelling-the-experiment-into-the-spreadsheet)
3. [Uploading the data](#uploading-the-data)
4. [Finishing the contribution process](#finishing-the-contribution-process)

## Preparing the metadata

For this scenario, we will create an arbitrary single-cell RNA-Seq experiment. First, we need to think about the layout
of the experiment. We start with the parental cell line, and work down from there:

```mermaid
graph LR;
A[KOLF2.2J];
B[kolf2_knock1_a];
C[kolf2_knock1_b];
E[kolf2_knock2_b];
F(Expression alteration strategy 1);
G(Expression alteration strategy 2);
J(Differentiation protocol A);
K(Differentiation protocol B)
H[kolf2_knockout1_cloneA_differentiationA_1day]
L[kolf2_knockout1_cloneB_differentiationB]
M[kolf2_knockout2_cloneB_differentiationB]


A-->F
A-->G

F-->B
F-->C
G-->E

B-->J
C-->K
E-->K

J-->H
K-->L
K-->M
```

As we can observe in the diagram, we start from a single parental cell line, and 2 different sets of knockout strategies
are applied; from these products, several clones are created and a few are selected, creating 2 branches:
- A branch with 2 clones selected that underwent the expression alteration strategy number 1
- A branch with only 1 clone selected that underwent the expression alteration strategy number 2

Each of these clones underwent an alternative differentiation protocol, resulting in the `differentiated cell lines` at
the end of the graph.

From here, although not represented, the experiment can go through a transcriptomics route (Library preparation --> sequence files)
or any other path, e.g. lipidomics.

## Modelling the experiment into the spreadsheet

In this section, we are going to fill out a spreadsheet based on the information above.

![spreadsheet_1](assets/spreadsheet_guide_1.png)

We will start with filling out overall details about the dataset. This is the first tab that you will find in the spreadsheet,
and collects general attributes regarding naming, description, point of contact, etc. For this tab, please **fill only
one row**. If you have more than one dataset, please fill out different spreadsheets, using the same IDs for biomaterials
that are shared.

![spreadsheet_2](assets/spreadsheet_guide_2.png)

The next tab that needs to be filled out is the **Cell line** tab, where information is collected about the cell line, its
provenance and what protocols it went through to be produced.

Here, we will fill out the three cell lines and the metadata we have about them: `kolf2_knock1_a`, `kolf2_knock_a`, `kolf2_knock1_b`.
We use the different rows to write down each cell line, and on each row, the attributes associated with that cell line.

![img_3.png](assets/spreadsheet_guide_3.png)

Once we have filled out the attributes for the cell lines, we find the **differentiated cell line** tab. Here, we will fill
out the attributes regarding differentiation and provenance; how many differentiated cell lines were generated, at which
timepoints and from which cell line they come from.

In our example, we have filled out the provenance (e.g. `kolf2_knock1_a_differentationA_1day` comes from the input cell line `kolf2_knock1_a`),
and attributes regarding how many days has the biomaterial gone through the differentiation protocol, amongst others.

A quick note to take here is that one `Cell line` can result in multiple `differentiated cell lines`, for example, if multiple
timepoints are taken from the same cell line. That is indicated by a shared `input cell line ID`.

![spreadsheet_4.png](assets/spreadsheet_guide_4.png)

After defining how many timepoints were taken in the experiment, it is time to define the library preparations produced
for each of those timepoints, as well as the provenance of these libraries and some basic metadata.

![spreadsheet_5.png](assets/spreadsheet_guide_5.png)

We are also going to define the sequence files generated, alongside an ID for the protocols and library preparation from which
they are generated.

![spreadsheet_6.png](assets/spreadsheet_guide_6.png)

Finally, we will fill out the protocols used throughout the whole experiment. Please use a unique ID to define the protocol,
but note that the protocol can be shared amongst datasets.

With this, we have successfully filled out a metadata spreadsheet and modelled an experiment, which would be to be uploaded into MorPhiC.
The next step is to prepare the data and upload it, alongside the metadata spreadsheet we just filled, into the upload area you were provided.


## Uploading the data

At this point, you should have been given an upload area identifier and credentials; if not, please <a href="mailto:enrique@ebi.ac.uk">email us</a>.
Once the data and metadata has been prepared, the next step is to upload the spreadsheet and the files to the upload area.

Please **upload everything to the root of the upload area**. 

For more details about the data upload process, please refer to the [How to upload data](how-to-upload-data-to-an-upload-area-using-morphic-util.md)
guidelines.


## Finishing the contribution process

Once your data and metadata is uploaded, please contact us to notify about it, including the short label of your dataset.

After notification, the data and metadata will go through QC and validation, and we will notify you if we find any issue
in the data or the metadata.


