# Courses and resources

## Free courses and tutorials

- Python For Cheminformatics-Driven Molecular Docking: [course page](https://pdb101.rcsb.org/news/67d9853eaddf75595bd158f7) · [notebooks](https://github.com/MolSSI-Education/iqb-2025/blob/main/README.md)
- MLChem, UW–Madison: [website](https://xuhuihuang.github.io/mlchem/) · [GitHub](https://github.com/xuhuihuang/mlchem)
- AI for Chemistry Bootcamp, Caltech: [website](https://julschleinitz.github.io/ai4chemistry-bootcamp/) · [tutorials](https://julschleinitz.github.io/ai4chemistry-bootcamp/tutorials/)
- DeepChem: [tutorials](https://deepchem.io/tutorials/) · [GitHub](https://github.com/deepchem/deepchem)
- MolSSI Education: [resources](https://education.molssi.org/resources.html)

## Curated dataset lists

- [Awesome materials and chemistry datasets](https://github.com/blaiszik/awesome-matchem-datasets): a community list of datasets for materials science and chemistry

## Datasets and databases

Public does not mean free to reuse. Check the licence of each dataset and record before commercial use.

| Resource | What it is | How you can use it |
|---|---|---|
| [PubChem](https://pubchem.ncbi.nlm.nih.gov/) | A free chemistry database run by the US National Institutes of Health | Identify an ingredient and standardise its structure; Calculate descriptors and search for similar compounds; Build QSAR and toxicity models |
| [ChEMBL](https://www.ebi.ac.uk/chembl/) | A curated database of bioactive molecules | Predict how active a molecule is against a target; Pick starting hits for a new project; Pretrain chemical language models |
| [BindingDB](https://www.bindingdb.org/) | A database of measured binding between proteins and small molecules | Predict binding affinity; Rank compounds in virtual screening; Build models that read both protein and ligand |
| [MoleculeNet](https://deepchem.readthedocs.io/en/latest/api_reference/moleculenet.html) | A set of benchmark datasets for molecular machine learning | Compare model types on the same task; Test transfer and multitask learning; Learn molecular machine learning on small datasets |
| [PDB](https://www.rcsb.org/) | The Protein Data Bank, the main archive of measured 3D structures | Design molecules to fit a binding site; Test docking methods against known poses; Prepare starting structures for simulation |
| [AlphaFold DB](https://alphafold.ebi.ac.uk/) | A database of protein structures predicted by AlphaFold | Study a target that has no measured structure; Check which regions of a model to trust; Judge which surfaces an antibody could reach |
| [UniProt](https://www.uniprot.org/) | The main reference database for protein sequences | Annotate a drug target; Study keratins and other hair proteins; Train protein language models |
| [SAbDab](https://opig.stats.ox.ac.uk/webapps/sabdab-sabpred/) | The Structural Antibody Database | Model antibody structure; Predict which residues touch the antigen; Study traits that affect whether an antibody can become a drug |
| [Observed Antibody Space](https://opig.stats.ox.ac.uk/webapps/oas/) | A large collection of antibody sequences | Train antibody language models; Generate new sequences or make them more human-like; Measure how diverse a set of antibodies is |
| [Open Targets](https://platform.opentargets.org/) | A platform that links drug targets to diseases | Rank targets for a disease; Look for new uses of existing drugs; Build a biomedical knowledge graph |
| [GEO](https://www.ncbi.nlm.nih.gov/geo/) | Gene Expression Omnibus, a public archive run by NCBI | Find genes that change with ageing or treatment; Search terms such as “skin barrier” or “melanocyte”; Predict response to a treatment |
| [GTEx](https://gtexportal.org/) | A study of gene activity across many healthy human tissues | Check where a target is active in the body; Study skin biology; Use genetics to prioritise targets |
| [DepMap](https://depmap.org/portal/) | The Cancer Dependency Map | Find genes that cancer cells need to survive; Predict which cell lines respond to a drug; Search for biomarkers |
| [LNP Atlas](https://lnp-atlas.kisti.re.kr/) | A database of lipid nanoparticle (LNP) formulations for nucleic acid delivery | Predict encapsulation and transfection; Rank new lipids; Choose which recipe to test next |
| [LIPID MAPS](https://www.lipidmaps.org/) | A reference resource for lipids and lipidomics | Standardise lipid names across datasets; Calculate descriptors with RDKit; Describe LNP lipids and cosmetic lipid ingredients |
| [Human Protein Atlas](https://www.proteinatlas.org/) | A map of where human proteins are found | Check that a target is present in skin or follicles; Filter targets by tissue; Search for biomarkers |
| [CELLxGENE](https://cellxgene.cziscience.com/) | A portal for single-cell datasets | Find which skin cell types express a gene; Train cell-type classifiers; Compare healthy and diseased tissue |
| [Human Cell Atlas](https://data.humancellatlas.org/) | An international project to map every human cell type | Build a reference map of a tissue; Find targets specific to one cell type; Study skin and hair follicle biology |
| [Open Beauty Facts](https://world.openbeautyfacts.org/) | A crowd-sourced database of cosmetic and personal care products | Read and clean INCI ingredient lists; See which ingredients appear together; Compare products on the market |
| [CosIng](https://ec.europa.eu/growth/tools-databases/cosing/) | The European Commission database of cosmetic ingredients | Match different names for one ingredient; Flag restricted substances; Classify ingredients by function |
| [CIR reports](https://www.cir-safety.org/) | Cosmetic Ingredient Review: safety assessments by an expert panel | Review the safety evidence for an ingredient; Extract findings into a knowledge base; Decide which ingredients need more testing |
| [EPA CompTox / ToxCast](https://comptox.epa.gov/dashboard/) | Chemical safety data from the US Environmental Protection Agency | Predict toxicity; Estimate risk from similar chemicals (read-across); Screen ingredients for concern |
| [Tox21](https://ntp.niehs.nih.gov/whatwestudy/tox21) | A joint US government programme to screen chemicals for toxicity | Train toxicity classifiers; Benchmark models; Study how a chemical may cause harm |
| [ECHA](https://echa.europa.eu/information-on-chemicals) | The chemicals database of the European Chemicals Agency | Check the hazard status of a substance; Screen ingredients against EU rules; Collect evidence for a safety file |
| [HMP](https://hmpdacc.org/) | The Human Microbiome Project, funded by the US National Institutes of Health | Study which microbes live on skin; Classify community types; Look for links between microbes and health |
| [MGnify](https://www.ebi.ac.uk/metagenomics/) | A microbiome resource run by EMBL-EBI | Compare skin or scalp communities; Group samples by what their microbes can do; Search for response biomarkers |
| [SRA](https://www.ncbi.nlm.nih.gov/sra) | Sequence Read Archive, the NCBI store of raw sequencing data | Re-analyse published studies; Build your own microbiome dataset; Train models on sequences |
| [SILVA](https://www.arb-silva.de/) | A curated reference set of ribosomal RNA genes | Name microbes in 16S or 18S data; Profile a microbiome sample; Label new sequences against a reference |
| [PoLyInfo](https://polymer.nims.go.jp/en/) | A polymer database from NIMS in Japan | Look up the properties of a polymer; Relate structure and processing to properties; Select candidate polymers (bulk download is not allowed) |
| [Polymer Genome](https://www.polymergenome.org/) | A web platform for polymer informatics | Estimate properties before synthesis; Screen candidate polymers; Design backwards from a target property |
| [PI1M](https://github.com/RUIMINMA1996/PI1M) | A benchmark set of about one million computer-generated polymers | Pretrain polymer models; Explore which structures are possible; Test generative methods |
| [NIST WebBook](https://webbook.nist.gov/chemistry/) | A physical chemistry reference from the US National Institute of Standards and Technology | Add solvent and ingredient properties to models; Check your own property values; Identify compounds from spectra |
| [Therapeutics Data Commons](https://tdcommons.ai/) | A collection of benchmark tasks for drug discovery | Test models in a repeatable way; Compare your model with published ones; Try transfer learning across tasks |
| [Hugging Face Datasets](https://huggingface.co/datasets) | A hub where the community shares datasets and models | Find data quickly; Load it straight into training code; Share your own dataset |
| [Zenodo](https://zenodo.org/) | An open repository for research outputs | Get the data behind a published paper; Find simulation and experimental data; Archive your own results |
| [BioStudies](https://www.ebi.ac.uk/biostudies/) | An EMBL-EBI archive that holds the data of life-science studies | Collect experimental results from papers; Connect a paper to its datasets; Build your own benchmark |
| [Kaggle](https://www.kaggle.com/datasets) | A data science community site owned by Google | Practise a method; Build a quick prototype; Check where the data came from before you trust it |
| [DrugBank](https://go.drugbank.com/) | A database of drugs and their targets | Find new uses for existing drugs; Predict drug interactions; Build drug and target networks |
| [SpecialChem](https://www.specialchem.com/) | A commercial platform for specialty chemical ingredients | Find ingredients for a formula; Look for substitutes; Search technical documents with an assistant |
| [UL Prospector](https://www.ulprospector.com/) | A raw material search platform from UL Solutions | Search for raw materials; Compare ingredients and suppliers; Get starting formulations |
