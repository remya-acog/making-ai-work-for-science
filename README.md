# Making AI Work for Science

Use cases from biopharma and consumer care: three Google Colab demos from a talk.

I built this talk for the Faculty Development Programme and Workshop on **Artificial Intelligence in Chemistry**, organised by the Department of Chemistry, CHRIST (Deemed to be University), Bangalore, 7–11 December 2026 (online).
LinkedIn posts about the programme: [post 1](https://lnkd.in/p/dmDqazV3) · [post 2](https://lnkd.in/p/dvBszT4v).

Speaker: Remya Ann Mathews K, Aganitha.

## Talk flow

The main idea: AI helps science most when it works in a loop that ends with an experiment.

| Section | What it covers |
|---|---|
| 1. Introduction | The AI-and-experiment loop, and published examples of AI that plans, designs, screens, predicts and runs experiments |
| 2. Use cases | A map of biopharma and consumer-care uses, from idea to product |
| 3. Biopharma examples | Protein structure prediction, hit finding, safety and ADMET (how a drug is absorbed, handled and cleared, and its toxicity) |
| 4. Consumer care examples | Fragrance, surfactants, skin safety |
| 5. Organic synthesis | Reaction optimisation and yield prediction |
| 6. How to start | Five steps that work in both fields, followed by the live demos |
| 7. Datasets and resources | Problem statements, public datasets, free courses and licence cautions |
| 8. Aganitha | Aganitha projects, including SitepKa and NitroSafeAI |
| Conclusions | The takeaways |

### Demos

The notebooks are in [`demo-notebooks`](demo-notebooks). Open one in Colab and run the cells from top to bottom.

| Demo | Question | Notebook | Run it |
|---|---|---|---|
| 1. Consumer care | Could this ingredient get through the skin? | [Ingredient_profiler.ipynb](demo-notebooks/Ingredient_profiler.ipynb) | [Open in Colab](https://colab.research.google.com/github/remya-acog/making-ai-work-for-science/blob/main/demo-notebooks/Ingredient_profiler.ipynb) |
| 2. Biopharma | Will this molecule dissolve in water? | [Solubility_prediction.ipynb](demo-notebooks/Solubility_prediction.ipynb) | [Open in Colab](https://colab.research.google.com/github/remya-acog/making-ai-work-for-science/blob/main/demo-notebooks/Solubility_prediction.ipynb) |
| 3. Organic synthesis | Can we find good reaction conditions in fewer experiments? | [Reaction_optimisation.ipynb](demo-notebooks/Reaction_optimisation.ipynb) | [Open in Colab](https://colab.research.google.com/github/remya-acog/making-ai-work-for-science/blob/main/demo-notebooks/Reaction_optimisation.ipynb) |

### Sources

- [Courses, tutorials and datasets](resources.md)
- Demo data: [ESOL (Delaney)](https://deepchemdata.s3-us-west-1.amazonaws.com/datasets/delaney-processed.csv), [PubChem](https://pubchem.ncbi.nlm.nih.gov) and the direct arylation data from [EDBO](https://github.com/b-shields/edbo) (Shields et al., [Nature 2021](https://doi.org/10.1038/s41586-021-03213-y)).
