# Research Papers

This page documents the **scientific research foundation** on which the REMEZ platform is built.

REMEZ is not a generic analytical system — it is based on **validated, peer-reviewed research methodologies** focused on pharmacovigilance and drug–drug interaction analysis.


### Primary Research

#### The Cardiovascular Safety of Anti-Obesity Drugs  
**Author**: Dr. Boris Gorelik  
**Year**: 2020  

**Title**:  
*The Cardiovascular Safety of Antiobesity Drugs: Analysis of Signals in the FDA Adverse Event Reporting System (FAERS) Database*

**Link**:  
https://gorelik.net/2020/03/11/the-cardiovascular-safety-of-antiobesity-drugs-analysis-of-signals-in-the-fda-adverse-event-report-system-database


### Research Overview

The research analyzes cardiovascular safety signals of anti-obesity medications using data from the **FDA Adverse Event Reporting System (FAERS)**.

Key characteristics of the research:

- Large-scale pharmacovigilance data analysis  
- Signal detection using **Reporting Odds Ratio (ROR)** methodology  
- Statistical confidence intervals (lower / upper bounds)  
- Longitudinal analysis across multiple years and quarters  


### Methodology Used in REMEZ

REMEZ directly implements the **core analytical methodology** described in the paper, including:

- Reporting Odds Ratio (ROR) calculations  
- Time-based filtering (years and quarters)  
- Drug–reaction pair analysis  
- Confidence interval evaluation  

The platform automates these calculations through an external pipeline service while preserving the original statistical logic.


### Validation & Scientific Integrity

- The methodology is **evidence-based**
- Results are **reproducible**
- Analysis follows established pharmacovigilance standards
- No heuristic or AI-generated statistical assumptions are introduced

REMEZ functions as a **technical implementation layer** on top of validated scientific research.


### Contributors

- **Research**: Dr. Boris Gorelik  
- **System Design & Engineering**:  
  - Eng. Leah Korol  
  - Eng. Talya Kazayof  


### Scope & Limitations

- The system reflects the methodology described in the referenced research
- REMEZ does not provide clinical recommendations
- Results are intended for **research and analytical purposes only**


### Related Documentation

- See **Documentation & References** for technical sources
- See **API Endpoints** for system-level access to analytical results
