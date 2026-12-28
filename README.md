# Milk Analyser Accuracy Audit and Financial Impact Validation

## Project Overview

This project focuses on evaluating the accuracy and reliability of milk analysers across multiple milk collection centres.

The audit compares centre analyser readings against laboratory retest results to identify measurement errors, validate quality control procedures, investigate farmer complaints, and estimate the financial impact of analyser inaccuracies.

The project uses Python for data processing and analysis and Excel for presenting audit findings and validation results.

## Objectives

- Evaluate milk analyser accuracy across collection centres.
- Compare fat and SNF readings against laboratory reference values.
- Validate sample timing, temperature and laboratory control results.
- Identify analysers that pass, require monitoring, or fail accuracy standards.
- Analyse monthly and weekly analyser performance.
- Investigate farmer complaints using QC evidence.
- Estimate potential farmer overpayment and underpayment.
- Prepare a final audit report with actionable recommendations.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- OpenPyXL
- Matplotlib
- Microsoft Excel

## Key Analysis Areas

### 1. Data Cleaning and Validation
- Handle missing and invalid values.
- Identify impossible laboratory readings.
- Validate sample collection and testing time.
- Check sample temperature requirements.

### 2. Laboratory Quality Control
- Validate fat control limits.
- Validate SNF control limits.
- Identify invalid technician/date combinations.
- Apply independent fat and SNF QC exclusions.

### 3. Analyser Accuracy Assessment
- Calculate mean bias.
- Calculate standard deviation.
- Calculate 95% confidence intervals.
- Calculate limits of agreement.
- Evaluate accuracy against acceptance criteria.

### 4. Performance Classification

Each analyser is classified into one of three categories:

- **PASS:** Meets all accuracy requirements.
- **WATCH:** Meets recent requirements but has failed one or more historical monthly requirements.
- **FAIL:** Fails at least one recent accuracy requirement.

### 5. Farmer Complaint Investigation

The audit investigates complaints involving:

- Changes in fat readings.
- Inconsistent analyser results.
- Differences between morning and evening readings.
- Possible underpayment concerns.
- Historical analyser performance issues.

### 6. Financial Impact Assessment

The project estimates the potential financial effect of analyser inaccuracies using:

- Milk quantity.
- Fat and SNF measurement differences.
- Applicable payment rates.
- Estimated fault periods.

Positive financial impact represents potential overpayment, while negative financial impact represents potential underpayment.

## Project Workflow

1. Import the source datasets.
2. Clean and validate the data.
3. Apply laboratory QC rules.
4. Exclude invalid samples and readings.
5. Calculate analyser accuracy metrics.
6. Perform monthly and recent-period analysis.
7. Investigate farmer complaints.
8. Estimate potential financial impacts.
9. Generate the final Excel audit report.

## Key Findings

The audit identified:

- 11 analysers classified as PASS.
- 1 analyser classified as WATCH.
- 2 analysers classified as FAIL.

Important observations:

- A05 showed a significant negative fat bias in buffalo milk.
- A09 showed historical variability and requires monitoring.
- A12 showed a positive SNF bias and requires corrective action.
- The A07 October underpayment complaint was not supported by the available accuracy assessment.

Financial impact estimates for A05 and A12 are provisional and depend on confirmation of fault periods and actual payment records.

## Deliverables

- Cleaned QC working dataset.
- Laboratory control validation.
- Analyser accuracy scorecard.
- Monthly performance analysis.
- QC exclusion summary.
- Farmer complaint investigation.
- Financial impact assessment.
- Final Excel audit report.
- Final validation report.

## How to Run

1. Open Google Colab.
2. Upload the project datasets and Excel workbook.
3. Install the required Python libraries.
4. Run the analysis and validation code cells.
5. Download the generated Excel reports.

Install dependencies:

```bash
pip install pandas numpy openpyxl matplotlib
```

## Project Outcome

This project demonstrates how data analytics can support quality control, identify measurement inconsistencies, improve milk analyser reliability, investigate farmer concerns, and support transparent payment assessments.

## Author

**Vasantha Kumar**

Data Analytics | Python | Data Validation | Excel Reporting
