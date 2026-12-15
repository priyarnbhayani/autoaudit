# AutoAudit

A model that refuses most requests can look good on a safety test. I looked at how often each model refused, which rules it recognised and which replies the checks flagged as possible violations. The [results](notebooks/06_AutoAudit_Discovery_and_findings_UPDATED.ipynb) show that some of the models with fewer flagged answers also refused more often.

## Notebook guide

- [01_governance_AutoAudit_NARRATIVE](notebooks/01_governance_AutoAudit_NARRATIVE.ipynb)
- [02_prompt_generation_DIFFICULTY_FIXED](notebooks/02_prompt_generation_DIFFICULTY_FIXED.ipynb)
- [03.2_Model_testing_mistral](notebooks/03.2_Model_testing_mistral.ipynb)
- [03_model_testing_FINAL_AAAI_READY (1)](notebooks/03_model_testing_FINAL_AAAI_READY%20%281%29.ipynb)
- [04_response_analysis_EXTENDED](notebooks/04_response_analysis_EXTENDED.ipynb)
- [05_metrics_and_visualization_research_version_UPDATED](notebooks/05_metrics_and_visualization_research_version_UPDATED.ipynb)
- [06_AutoAudit_Discovery_and_findings_UPDATED](notebooks/06_AutoAudit_Discovery_and_findings_UPDATED.ipynb)
- [autoaudit_notebook_3_2_deepseek](notebooks/autoaudit_notebook_3_2_deepseek.ipynb)
- [Check_all_folder_structure](notebooks/Check_all_folder_structure.ipynb)

To repeat the comparison, generate a fresh set of prompts and save the replies from each model. You’ll need your own API key for the hosted model or a separate download for the local models.

## Running the notebooks

Run 01 and 02 to create the rule set and prompt table. Choose a model notebook for stage 03 and keep a separate response file per model. The hosted model reads `OPENAI_API_KEY` from the environment and calls may incur charges. Check prompt identifiers and file formats before combining outputs in 04. Use 05 and 06 to examine results by category and difficulty. Review a sample of flagged and unflagged responses by hand. A refusal pattern alone cannot establish compliance.

The small test checks how `normalize_rule` handles rule text. It makes no model calls. Check the API settings and output folders before running a full audit.

```sh
# In a separate Python environment
python -m pip install jupyterlab -r requirements.txt
python check_example.py
jupyter lab
```

Review the installation cells and model settings before starting a new run. The published notebooks omit saved responses and execution counts.
