# AI Assistance Log

How Generative AI was used in this project (Digital Hub AI-Assisted Data Analytics Final Project).

| Phase | AI assistant | How it was used | Human check |
|---|---|---|---|
| Dataset selection | Claude (Anthropic) | Compared candidate datasets against the brief (missing values, outliers, target) | Verified every claim in pandas |
| Data cleaning | Claude | Recommended how to treat structural blanks, negative charges and outliers; explained the IQR limits on zero-inflated columns | Each rule proven with a check (e.g. internet blanks = 'No internet' customers) and logged in cleaning_log.csv |
| EDA | Claude | Suggested the chart plan and the colour system | Every expected value re-computed in the notebook |
| Modeling | Claude | Proposed the pipeline, flagged leakage columns, and spotted the tenure 1-3 labelling trap | Robustness check on tenure >= 4 months |
| Insights | Claude | Drafted the executive summary, model explanation and recommendations | All numbers inserted from notebook variables; insight sentences generated automatically by the Python engine |

Generated: 2026-11-15 06:21
