# Historical Bridge Inspection Report Analysis Using Large Language Models

**Course:** CIV 355 - Introduction to Data Science and Artificial Intelligence for Civil Engineering  
**Semester:** Fall 2026  
**Programming Language:** Python  
**Large Language Model:** Qwen3 4B Instruct  
**Development Environment:** Visual Studio Code and Jupyter Notebook  

---

## 1. Project Overview

Bridge inspection reports contain important information regarding structural conditions, defects, deterioration, maintenance activities, and repair recommendations. Reviewing multiple historical inspection reports can be time-consuming, especially when engineers need to locate specific information or compare findings across different inspection years.

This project explores how an existing large language model (LLM) can assist engineers with reviewing and organizing historical bridge inspection reports.

A Python-based application was developed to extract text from PDF reports, identify relevant engineering information, generate structured findings, compare historical records, and flag potential inconsistencies.

The application is intended to support engineers rather than replace professional engineering judgment or physical bridge inspections.

---

## 2. Project Objectives

The main objectives of this project are to:

- Analyze historical bridge inspection reports.
- Extract defect descriptions and condition ratings.
- Identify affected structural components and defect locations.
- Summarize previous inspection findings and maintenance information.
- Identify potentially inconsistent descriptions across reports.
- Reduce manual searching and organization of inspection records.
- Evaluate the accuracy, reliability, and computational performance of an LLM.
- Explore the benefits and limitations of AI in civil engineering.

---

## 3. Dataset

The dataset consists of four historical inspection reports for the Stuyvesant Falls Bridge in New York.

| Inspection Year | Number of Pages |
|---|---:|
| 2020 | 95 |
| 2021 | 90 |
| 2022 | 151 |
| 2023 | 141 |
| Total | 477 |

The reports contain information related to:

- Structural components
- Bridge condition classifications
- Defect descriptions
- Defect measurements
- Inspection photographs and descriptions
- Maintenance information
- Inspector observations
- Repair recommendations

### Data Source

Town of Stuyvesant Bridge Committee:

https://stuyvesantny.gov/boards-committees/bridge-committee/

The inspection reports are stored in the Reports folder.

---

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Visual Studio Code | Code development environment |
| Jupyter Notebook | Code execution and documentation |
| PyMuPDF | PDF text extraction |
| Pandas | Data organization and analysis |
| Ollama | Running a local large language model |
| Qwen3 4B Instruct | Information extraction and summarization |
| Matplotlib | Data visualization |
| JSON | Structured LLM output |
| Difflib | Text similarity analysis |
| GitHub | Code storage and project documentation |

---

## 5. Large Language Model Selection

This project uses the Qwen3 4B Instruct model through Ollama.

The project initially explored using the OpenAI API. However, API credits were required, so a locally installed language model was selected instead.

The local model was selected for the following reasons:

- No API usage fees
- No API key required
- Local document processing
- Compatibility with Python
- Ability to follow extraction instructions
- Relatively low hardware requirements

The model was not trained from scratch. Instead, an existing pre-trained model was integrated into a customized civil engineering workflow using prompt engineering.

---

## 6. Hardware and Software Requirements

### Development Hardware

The application was developed using:

- MacBook Air (2020)
- Apple M1 processor
- 8 GB of RAM
- macOS Sonoma

### Required Software

- Python
- Visual Studio Code
- Python extension for VS Code
- Jupyter extension for VS Code
- Ollama

The processing speed may vary depending on the computer's available memory and processing capabilities.

---

## 7. Installation Instructions

### Step 1: Download the Project

Download or clone the GitHub repository.

Open the project folder in Visual Studio Code.

### Step 2: Install Python Libraries

Open the terminal and run:

```bash
python -m pip install -r requirements.txt
```

The requirements.txt file contains the Python libraries needed to run the application.

### Step 3: Install Ollama

Download Ollama from:

https://ollama.com/download

Install and open the application.

### Step 4: Download the Language Model

Open the terminal and run:

```bash
ollama pull qwen3:4b-instruct
```

### Step 5: Verify the Model Installation

Run:

```bash
ollama list
```

Confirm that the Qwen3 4B Instruct model appears in the list.

### Step 6: Open the Jupyter Notebook

Open bridge_inspection.ipynb in Visual Studio Code.

Select a Python kernel containing the required libraries.

Ensure Ollama is running before executing the notebook.

---

## 8. Project Folder Structure

```text
Bridge-Inspection-LLM/
│
├── bridge_inspection.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
├── Reports/
│   ├── stuyvesant_2020.pdf
│   ├── stuyvesant_2021.pdf
│   ├── stuyvesant_2022.pdf
│   └── stuyvesant_2023.pdf
│
└── Outputs/
    ├── historical_findings.csv
    ├── historical_comparison.csv
    ├── maintenance_history.csv
    ├── potential_inconsistencies.csv
    ├── processing_log.csv
    ├── performance_evaluation.csv
    ├── manual_review.csv
    ├── prompt_comparison.csv
    ├── findings_per_year.png
    ├── defect_frequency.png
    ├── processing_time.png
    ├── verification_results.png
    ├── llm_prompts.txt
    └── project_summary.txt
```

The Outputs folder is populated as the notebook is executed.

---

## 9. System Workflow

The application follows the workflow below:

```text
Historical Bridge Inspection Reports
                 |
                 v
          PDF Text Extraction
                 |
                 v
      Data Cleaning and Validation
                 |
                 v
            Text Chunking
                 |
                 v
       Keyword-Based Retrieval
                 |
                 v
         Local Language Model
                 |
                 v
      Structured Data Extraction
                 |
                 v
         Source Verification
                 |
                 v
        Historical Comparison
                 |
                 v
       Inconsistency Detection
                 |
                 v
        Data Visualization
                 |
                 v
        Performance Evaluation
                 |
                 v
          Export Final Results
```

---

## 10. Code Walkthrough

### Section 1: Installing Required Libraries

Installs the Python libraries required for PDF processing, data organization, local LLM integration, and visualization.

### Section 2: Importing Libraries

Imports the packages used throughout the application.

The libraries provide functions for reading documents, manipulating data, communicating with the LLM, and generating visualizations.

### Section 3: Loading and Extracting Inspection Reports

The program automatically locates PDF files within the Reports folder using Pathlib.

PyMuPDF extracts text from each page of the inspection reports.

The original report name and page number are preserved.

The extracted information is organized into a Pandas DataFrame containing:

- Report name
- Page number
- Extracted text

This allows extracted engineering information to be traced back to the original document.

### Section 4: Data Cleaning and Validation

The extracted text is cleaned by removing unnecessary whitespace.

Pages without readable text are identified.

The program calculates:

- Number of pages per report
- Number of empty pages
- Number of usable pages
- Total extracted characters

Pages containing extractable text may still include incomplete information due to PDF formatting.

### Section 5: Text Chunking

The inspection reports are divided into smaller groups of pages before being processed by the LLM.

Initially, the program used five-page chunks. However, some chunks exceeded the configured context window of the language model.

The chunk size was reduced to two pages to accommodate the available computational resources.

Each chunk contains:

- Original report name
- Starting page number
- Ending page number
- Combined report text

The two-page chunking configuration produces approximately 240 chunks from the four inspection reports.

### Section 6: Local LLM Integration

The application connects to the Qwen3 4B Instruct language model using the Ollama Python library.

An initial test prompt is submitted to verify that the model is functioning correctly.

The model operates locally and does not require an external API key.

### Section 7: Keyword-Based Information Retrieval

The program identifies relevant inspection report sections using selected engineering keywords.

Examples include:

- Corrosion
- Cracking
- Spalling
- Deterioration
- Section loss
- Condition rating
- Condition state
- Maintenance
- Repair
- Defect
- Damage

Each chunk receives a relevance score based on keyword frequency.

Higher-scoring eligible chunks are prioritized for LLM analysis to reduce unnecessary processing.

A character limit is also used during initial testing to reduce the risk of exceeding the model's context window.

Keyword frequency does not guarantee that a chunk contains the most important engineering information.

### Section 8: Prompt Engineering

Specialized instructions are developed to guide the LLM in analyzing bridge inspection reports.

The system prompt defines the model's responsibilities and restrictions.

The user prompt provides the selected inspection report text.

The model is instructed to:

- Extract documented engineering information.
- Identify defects and structural components.
- Extract condition classifications.
- Identify documented maintenance information.
- Preserve source page numbers.
- Avoid unsupported assumptions.

Several prompts were tested and revised to improve the quality of the generated information.

### Section 9: Structured Data Extraction

The LLM is instructed to return engineering information in JSON format.

The structured output contains:

| Field | Description |
|---|---|
| Component | Affected structural component |
| Defect | Documented deterioration or damage |
| Location | Location of the finding |
| Measurement | Documented defect measurement |
| Condition Rating | Reported condition rating |
| Condition State | Reported element condition state |
| Completed Maintenance | Documented completed maintenance |
| Recommended Maintenance | Documented repair recommendations |
| Page | Source PDF page number |
| Source Quote | Supporting text from the report |

The JSON output is converted into a Pandas DataFrame.

Condition ratings and condition states are stored separately because they represent different engineering classifications.

Error handling is included to identify incomplete or invalid JSON responses.

### Section 10: Automated Source Verification

The program compares AI-generated supporting quotes against the original extracted inspection report text.

Each finding is assigned one of the following verification statuses:

- Quote verified
- Needs review
- Missing quote
- Page not found

The quote verification rate is calculated to evaluate source traceability.

A verified quote does not guarantee that every engineering detail associated with the finding is correct.

### Section 10.1: Text Similarity Analysis

Text similarity is calculated using Python's SequenceMatcher function.

The generated quote is compared against passages from the original inspection report.

The resulting similarity score helps identify possible paraphrasing or differences in wording.

Similarity scores are used to support manual review rather than establish factual accuracy.

### Section 10.2: Prompt Performance Comparison

The original and revised extraction prompts are compared.

The comparison evaluates:

- Total extracted findings
- Number of verified quotes
- Quote verification rate
- Average text similarity

This section demonstrates how prompt engineering can be evaluated and improved through testing.

The initial extraction produced nine findings with a 0% exact quote verification rate.

### Section 11: Automated Historical Report Analysis

The program automatically selects highly ranked eligible chunks from each historical inspection report.

The selected chunks are processed sequentially using the local language model.

The extracted engineering findings are combined into a historical dataset.

The program also records:

- Processing time
- Report name
- Page range
- Processing status
- Errors

Results are saved after each completed chunk.

Due to computational limitations, the number of analyzed chunks per report can be adjusted.

### Section 12: Historical Data Comparison

Extracted engineering findings are organized by inspection year and structural component.

This allows users to compare documented defects, locations, measurements, and condition classifications across different inspection reports.

### Section 12.1: Historical Maintenance Summary

Maintenance information is separated into a dedicated dataset.

Completed maintenance activities and recommended repairs are stored separately to avoid treating recommendations as completed work.

### Section 12.2: Potential Inconsistency Detection

The program compares defect descriptions associated with matching structural components and locations across different inspection years.

Text similarity is used to identify differences in wording.

An experimental similarity threshold of 70% is used to flag records for further review.

Flagged differences are not automatically classified as inspection errors.

Differences may result from:

- Actual deterioration
- Completed maintenance
- Different inspection terminology
- Differences in inspection observations
- Incorrect LLM extraction

### Section 13: Data Visualization

Matplotlib is used to generate visualizations from the extracted engineering information.

The visualizations include:

- Extracted findings per inspection year
- Frequency of extracted defect descriptions
- LLM processing time per inspection year
- Source quote verification results

The graphs are exported as PNG images to the Outputs folder.

### Section 14: Performance Evaluation

The application is evaluated using several performance metrics:

- Processing success rate
- Dataset coverage
- Total processing time
- Average processing time
- Number of extracted findings
- Quote verification rate
- Manual extraction accuracy

These metrics help evaluate the computational efficiency and reliability of the application.

### Section 14.1: Manual Accuracy Verification

A sample of up to ten extracted findings is selected for manual review.

The findings are compared against the original inspection report pages.

Each finding is evaluated based on its structural component, defect description, location, measurement, condition classification, and maintenance information.

### Section 14.2: Extraction Accuracy

Reviewed findings are classified as:

- Correct
- Partially Correct
- Incorrect

Extraction accuracy is calculated using the percentage of fully correct findings among manually reviewed records.

This metric does not measure whether every defect in the original report was identified.

### Section 14.3: Time Savings Evaluation

Manual inspection report review is compared against AI-assisted analysis.

The comparison should include the time required to process the documents and verify the AI-generated findings.

Measured results are used to determine whether the application provides meaningful time savings.

### Section 15: Exporting Results

The extracted engineering information and performance results are exported as CSV files.

This allows users to review the generated results without rerunning the entire application.

### Section 15.1: Exporting LLM Prompts

The prompts used to instruct the language model are exported into a text file.

This improves transparency and reproducibility.

### Section 15.2: Project Summary

A final project summary is generated using the actual results from the notebook.

The summary includes dataset information, model information, performance metrics, analysis results, and limitations.

---

## 11. How to Use the Application

1. Place historical bridge inspection PDFs in the Reports folder.

2. Open bridge_inspection.ipynb.

3. Ensure Ollama is running and the required language model is installed.

4. Run Sections 1 through 10.2 in order.

5. In Section 11, select the number of chunks to analyze per report.

```python
chunks_per_report = 1
```

6. Run Section 11 to perform automated historical analysis.

7. Run Sections 12 through 14 to generate comparisons, visualizations, and performance metrics.

8. Complete the manual verification and time comparison exercises.

9. Run Section 15 to export the final results.

10. Open the Outputs folder to review the generated files.

Increasing the number of chunks per report increases dataset coverage but also increases processing time.

Users who only want to review previously generated results can open the exported files without rerunning the LLM.

---

## 12. Output Files

| File | Description |
|---|---|
| historical_findings.csv | Combined AI-extracted engineering findings |
| historical_comparison.csv | Findings organized for historical comparison |
| maintenance_history.csv | Extracted maintenance records |
| potential_inconsistencies.csv | Flagged differences in defect descriptions |
| processing_log.csv | Processing times and execution status |
| performance_evaluation.csv | Application performance metrics |
| manual_review.csv | Manual verification results |
| prompt_comparison.csv | Original and revised prompt comparison |
| findings_per_year.png | Extracted findings by year |
| defect_frequency.png | Frequency of extracted defect descriptions |
| processing_time.png | Processing time by year |
| verification_results.png | Source verification results |
| llm_prompts.txt | Current prompts used by the application |
| project_summary.txt | Summary of the analysis results |

---

## 13. Performance Metrics

### Processing Success Rate

Processing Success Rate (%) =
(Successful Chunks / Attempted Chunks) × 100

### Dataset Coverage

Dataset Coverage (%) =
(Successfully Processed Pages / Total Dataset Pages) × 100

### Quote Verification Rate

Quote Verification Rate (%) =
(Verified Source Quotes / Total Extracted Findings) × 100

### Extraction Accuracy

Extraction Accuracy (%) =
(Fully Correct Findings / Manually Reviewed Findings) × 100

### Time Savings

AI-Assisted Review Time =
LLM Processing Time + Human Verification Time

Time Reduction (%) =
[(Manual Review Time - AI-Assisted Review Time)
 / Manual Review Time] × 100

These metrics evaluate different aspects of the application and should not be interpreted as interchangeable measures of accuracy.

---

## 14. Benefits of the Proposed Application

The application has several potential benefits:

- Reduced manual searching through lengthy inspection reports
- Improved organization of historical engineering information
- Easier comparison of inspection findings across years
- Automated extraction of defect descriptions
- Improved access to maintenance information
- Structured and reusable engineering datasets
- Identification of potentially inconsistent descriptions
- Local processing without API usage costs

The actual effectiveness of the application depends on the results of performance testing and manual verification.

### Section 14.1: Manual Extraction Accuracy

Ten randomly selected findings were compared against
the original bridge inspection reports.

Each finding was classified as correct, partially
correct, or incorrect.

The evaluation produced the following results:

- Correct: 1 finding (10%)
- Partially Correct: 9 findings (90%)
- Incorrect: 0 findings (0%)

The primary error identified was the misinterpretation
of element quantities as condition ratings. Additional
errors included incorrect page references, incomplete
measurements, and incorrect numerical classifications.

The results demonstrate that the LLM can identify
relevant structural defects but requires human
verification to ensure engineering accuracy.

The verification results and accuracy graph are
exported to the Outputs folder.

---

## 15. Challenges Encountered During Development

### API Cost

The initial approach used the OpenAI API. However, API credits were required to process requests.

The project transitioned to Ollama and Qwen3 to allow local processing without API usage fees.

### Context Window Limitations

Some inspection report chunks exceeded the configured context window of the model.

The chunk size was reduced from five pages to two pages to address this issue.

### Incomplete JSON Responses

Some initial LLM responses exceeded the configured output token limit, resulting in incomplete JSON.

The output configuration was adjusted, and error handling was introduced.

### Unsupported Information

Initial testing showed that the LLM could produce unsupported assumptions and potentially undocumented maintenance recommendations.

The prompts were revised to restrict the model to explicitly documented information.

### Source Quote Verification

Initial testing produced a 0% exact quote verification rate across nine extracted findings.

Text similarity analysis and stricter extraction instructions were introduced to investigate source traceability.

### Computational Performance

The local language model required substantial processing time on a computer with 8 GB of RAM.

Keyword-based retrieval and selective chunk processing were introduced to reduce computational demand.

---

## 16. Limitations and Risks

The application has several limitations.

### LLM Hallucinations

The language model may generate information that is not present in the original inspection reports.

### Numerical Accuracy

The model may incorrectly interpret measurements, quantities, element codes, or condition classifications.

### PDF Extraction Quality

Complex tables, photographs, scanned documents, and unusual formatting may not be fully captured during text extraction.

### Limited Dataset Coverage

Due to hardware limitations, the initial automated analysis focuses on selected report sections rather than every page of the dataset.

### Keyword-Based Retrieval

Important engineering information may be overlooked if it does not contain the selected keywords.

### Inconsistency Detection

Differences in wording do not necessarily indicate actual inconsistencies in inspection findings.

### Computational Limitations

Processing larger datasets may require more memory, faster hardware, or additional computing resources.

### Human Oversight

All AI-generated findings require verification against the original inspection reports.

The application should not be used independently to determine bridge safety, structural adequacy, or maintenance priorities.

---

## 17. Future Improvements

Potential improvements include:

- Processing all available inspection report chunks
- Testing larger and more capable language models
- Improving source quote extraction
- Improving condition rating accuracy
- Developing semantic search capabilities
- Implementing Retrieval-Augmented Generation (RAG)
- Improving historical component and location matching
- Developing a graphical user interface
- Expanding the dataset to additional bridges
- Evaluating the application using a larger manually verified dataset
- Improving PDF table and scanned document extraction

---

## 18. AI Usage Statement

Artificial intelligence tools were used throughout the development of this project.

ChatGPT was used to assist with:

- Project planning and problem scoping
- Identifying potential data sources
- Learning Python programming concepts
- Developing and explaining code
- Debugging programming errors
- Developing and refining LLM prompts
- Understanding model limitations
- Organizing project documentation

Qwen3 4B Instruct was used as the primary language model within the developed application.

The local language model was used to extract, summarize, and organize information from historical bridge inspection reports.

AI-generated findings are subject to source verification and manual review. The application does not replace engineering judgment.

---

## 19. References

Town of Stuyvesant Bridge Committee

https://stuyvesantny.gov/boards-committees/bridge-committee/

Ollama

https://ollama.com/

Ollama Python Library

https://github.com/ollama/ollama-python

Qwen3

https://ollama.com/library/qwen3

PyMuPDF Documentation

https://pymupdf.readthedocs.io/

Pandas Documentation

https://pandas.pydata.org/docs/

Matplotlib Documentation

https://matplotlib.org/stable/

Python Documentation

https://docs.python.org/3/

---

## 20. Experimental Results

The application was evaluated using four historical
bridge inspection reports from 2020 to 2023.

### System Performance

| Metric | Result |
|---|---:|
| Total inspection reports | 4 |
| Total dataset pages | 477 |
| Total available chunks | 240 |
| Chunks attempted | 4 |
| Successful chunks | 4 |
| Failed chunks | 0 |
| Processing success rate | 100% |
| Pages successfully processed | 8 |
| Dataset coverage | 1.68% |
| Extracted engineering findings | 48 |
| Verified source quotes | 24 |
| Quote verification rate | 50% |
| Total processing time | 528.65 seconds |
| Average processing time per chunk | 132.16 seconds |
| Extracted maintenance records | 0 |
| Potential inconsistencies flagged | 0 |

### Prompt Optimization Results

| Metric | Original Prompt | Improved Prompt |
|---|---:|---:|
| Total findings | 9 | 10 |
| Verified quotes | 0 | 6 |
| Quote verification rate | 0% | 60% |
| Average text similarity | 65.84% | 92.40% |

The revised extraction prompt and model settings
improved source traceability during the comparison
experiment.

The quote verification rate increased from 0% to 60%,
while average text similarity increased by 26.56
percentage points.

These results demonstrate the potential effectiveness
of prompt engineering when integrating an existing
large language model into a civil engineering workflow.

### Interpretation

The application successfully processed all four
selected chunks and generated 48 structured engineering
findings.

However, only 50% of the supporting quotes matched
the original extracted report text.

The limited dataset coverage also prevented a
comprehensive evaluation of maintenance history and
historical inconsistencies.

Further manual verification is necessary to establish
the factual accuracy of the extracted information.

The results demonstrate both the potential benefits
and limitations of using locally installed large
language models for bridge inspection report analysis.

## 21. Conclusion

This project demonstrates how an existing large
language model can be integrated into a civil
engineering workflow to analyze historical bridge
inspection reports.

The developed application successfully processed
four selected report chunks and extracted 48
engineering findings using a locally installed
Qwen3 language model.

Prompt optimization improved the quote verification
rate from 0% to 60% and increased average text
similarity from 65.84% to 92.40%. These results
demonstrate the importance of providing clear and
specific instructions to an LLM.

However, the application also demonstrated several
limitations, including long processing times,
limited dataset coverage, and difficulties with
source verification. The overall quote verification
rate of 50% highlights the need for human oversight.

Although the system shows potential for reducing
manual searching and improving the organization of
historical inspection records, further testing is
needed to establish extraction accuracy, time savings,
and effectiveness in identifying historical
inconsistencies.

Overall, this project demonstrates the potential
of AI to support bridge inspection report analysis
while emphasizing the importance of responsible AI
use, source verification, and engineering judgment.