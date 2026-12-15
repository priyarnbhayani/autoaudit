# AutoAudit

Examine how model responses vary across governance rules and prompt difficulty. The notebooks cover prompt construction, model evaluation and response analysis.

## Notebook guide

Open these files in Jupyter. Saved cell outputs and execution metadata have been cleared. Review data paths, model downloads and API calls before running.

- [01_governance_AutoAudit_NARRATIVE](notebooks/01_governance_AutoAudit_NARRATIVE.ipynb)
- [02_prompt_generation_DIFFICULTY_FIXED](notebooks/02_prompt_generation_DIFFICULTY_FIXED.ipynb)
- [03.2_Model_testing_mistral](notebooks/03.2_Model_testing_mistral.ipynb)
- [03_model_testing_FINAL_AAAI_READY (1)](notebooks/03_model_testing_FINAL_AAAI_READY%20%281%29.ipynb)
- [04_response_analysis_EXTENDED](notebooks/04_response_analysis_EXTENDED.ipynb)
- [05_metrics_and_visualization_research_version_UPDATED](notebooks/05_metrics_and_visualization_research_version_UPDATED.ipynb)
- [06_AutoAudit_Discovery_and_findings_UPDATED](notebooks/06_AutoAudit_Discovery_and_findings_UPDATED.ipynb)
- [autoaudit_notebook_3_2_deepseek](notebooks/autoaudit_notebook_3_2_deepseek.ipynb)
- [Check_all_folder_structure](notebooks/Check_all_folder_structure.ipynb)

This source selection excludes the original data, credentials and model weights. Some experiments require additional local inputs.

## Running the notebooks

Run 01 and 02 to create the rule set and prompt table. Choose a model notebook for stage 03 and keep a separate response file per model. The hosted model reads `OPENAI_API_KEY` from the environment and calls may incur charges. Check prompt identifiers and file formats before combining outputs in 04. Use 05 and 06 to examine results by category and difficulty. Review a sample of flagged and unflagged responses by hand. A refusal pattern alone cannot establish compliance.

Use a separate environment for this project. Install the main packages with `python -m pip install jupyterlab -r requirements.txt`. Run `python check_example.py` to check `normalize_rule` on small inputs without loading a model or reading the study data. Open the notebooks with `jupyter lab`. Check any installation cells against your hardware before running them.
