# AutoAudit

Some models in the [study](notebooks/06_AutoAudit_Discovery_and_findings_UPDATED.ipynb) had fewer flagged replies but also refused more requests. To understand why, I compared which rules the models recognised, how often they declined to answer and which replies the automated checks flagged for review.

## Notebook guide

- [01. Selecting the rules](notebooks/01_governance_AutoAudit_NARRATIVE.ipynb)
- [02. Writing prompts at different levels of difficulty](notebooks/02_prompt_generation_DIFFICULTY_FIXED.ipynb)
- [03. Testing Mistral](notebooks/03.2_Model_testing_mistral.ipynb)
- [03. Testing the hosted model](notebooks/03_model_testing_FINAL_AAAI_READY%20%281%29.ipynb)
- [03. Testing DeepSeek](notebooks/autoaudit_notebook_3_2_deepseek.ipynb)
- [04. Reviewing model replies](notebooks/04_response_analysis_EXTENDED.ipynb)
- [05. Metrics and plots](notebooks/05_metrics_and_visualization_research_version_UPDATED.ipynb)
- [06. Findings](notebooks/06_AutoAudit_Discovery_and_findings_UPDATED.ipynb)
- [Project folders and checks](notebooks/Check_all_folder_structure.ipynb)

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
