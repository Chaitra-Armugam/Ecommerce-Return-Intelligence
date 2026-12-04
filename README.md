# E-Commerce Customer Return & Support Intelligence System

## Business problem
Product returns cost online stores money, and support teams lose time reading tickets and searching return policies.

## Goal
Spot likely returns early, sort customer complaints, and help support agents answer correctly from company policy.

## Planned components
| Stage | Component | Tools (planned) | Status |
|---|---|---|---|
| 1 | Return-risk model with explanations | Pandas, scikit-learn, XGBoost, SHAP | Not started |
| 2 | Support ticket classifier (issue, sentiment, urgency) | LLM, prompt engineering | Not started |
| 3 | Return-policy Q&A with sources | RAG, LangChain, vector database | Not started |
| 4 | Combined API and cloud deployment | FastAPI, Docker, AWS (S3, Bedrock, EC2) | Not started |
| 5 | Business dashboard | Power BI | Not started |

## Data
To be selected. Any synthetic data (such as tickets, policies or return flags) will be clearly labelled here.

## Evaluation plan
- Return-risk model: recall, F1, PR-AUC against a logistic regression baseline
- Ticket classifier: accuracy and F1 on hand-labelled tickets
- RAG: faithfulness, context recall, answer relevance, latency and cost

## Results
Will be added as each stage is completed.
