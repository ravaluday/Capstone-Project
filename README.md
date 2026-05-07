**Prescription Drug Utilization Inefficiencies in Medicare Part D**

**Overview**

This Business Analytics capstone project analyzes prescription drug utilization inefficiencies in Medicare Part D, with practical implications for CVS Health/Aetna. The project focuses on how provider-level prescribing behavior, utilization intensity, and cost inefficiency contribute to rising prescription drug spending.

Instead of looking only at drug prices, this project examines how prescribing patterns vary across providers and how those differences can create unnecessary costs. Using Medicare Part D provider-level data, the project identifies high-cost providers, compares efficiency measures, and recommends targeted strategies for better cost management.

**Business Problem**

Prescription drug spending continues to increase across the U.S. healthcare system. For insurers and pharmacy benefit managers, managing these costs requires understanding not only medication prices but also provider prescribing behavior.

Some providers may have high total drug costs because they serve a large number of patients, while others may have high costs because of expensive prescribing patterns. The challenge is to identify which providers are driving costs and whether those costs are caused by utilization volume, cost inefficiency, or both.

**Objective**

The objective of this project is to use data analytics to identify provider-level prescription drug cost drivers and recommend strategies to reduce unnecessary spending while maintaining quality of care and patient access.

The project aims to analyze drug cost and utilization patterns, identify inefficient providers, predict future high-cost providers, and develop a provider segmentation framework for targeted intervention.

**Data Source**

Dataset: CMS Medicare Part D Prescriber Public Use File
Source: Centers for Medicare & Medicaid Services
Link: https://data.cms.gov/provider-summary-by-type-of-service/medicare-part-d-prescribers

The dataset includes provider-level Medicare Part D prescription drug information such as total drug cost, total claims, total beneficiaries, provider specialty, and utilization indicators.

**Methodology**

This project follows a structured analytics framework that includes descriptive, diagnostic, predictive, and prescriptive analysis.

Descriptive analysis was used to summarize overall prescription drug spending, provider-level utilization, cost per claim, cost per beneficiary, and spending distribution across providers.

Diagnostic analysis was used to identify the key drivers of high drug costs. The analysis examined the relationship between total drug cost, utilization metrics, and cost-efficiency measures.

Predictive analysis was used to estimate future provider-level drug spending. Linear Regression and Random Forest Regression models were applied to evaluate whether historical prescribing patterns can identify future high-cost providers.

Prescriptive analysis was used to translate the analytical results into business recommendations. Providers were segmented based on total drug cost and cost per claim to determine which groups require targeted intervention.

**Key Findings**

The analysis shows that prescription drug spending is highly concentrated among a relatively small group of providers. High total drug cost is influenced by both utilization volume and cost inefficiency.

The findings also suggest that cost inefficiency can occur independently of prescription volume. This means that a provider may not have the highest number of claims but may still have high cost intensity per prescription or per beneficiary.

Predictive modeling showed that historical prescribing behavior can be useful for identifying future high-cost providers. This supports a proactive approach to prescription drug cost management.

**Recommendations**

Based on the analysis, the project recommends creating provider-level cost monitoring dashboards, identifying high-cost providers using predictive models, and using provider benchmarking to compare prescribing behavior across similar provider groups.

The project also recommends targeted outreach for providers with high cost intensity, prescribing audits for providers with both high total cost and high cost per claim, and cost-awareness initiatives to encourage more efficient prescribing decisions.

**Business Value**

This project demonstrates how data analytics can help healthcare organizations improve prescription drug cost management. By identifying provider-level cost drivers, insurers can focus resources on the providers and prescribing patterns with the greatest financial impact.

The approach can support better decision-making, improved operational efficiency, more effective provider outreach, and sustainable prescription drug cost reduction.

**Tools Used**

Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn
Excel
CMS Medicare Part D Prescriber Public Use File

**Conclusion**

This project shows how provider-level analytics can be used to understand and manage prescription drug spending. By combining descriptive, diagnostic, predictive, and prescriptive analytics, the project identifies utilization inefficiencies and provides practical recommendations for targeted cost management.

For organizations such as CVS Health/Aetna, this approach can support proactive decision-making, improve cost efficiency, and help maintain quality care while reducing unnecessary prescription drug expenses.

**Author**

**Uday Raval**
