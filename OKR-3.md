# 🛰️ Crime Data Inc Entrepreneurial Report
**Author:** Gurjot Singh  
**Date:** September 2024  

---

## 🔹 0. Company Summary

**CrimeData Inc** is a data analytics company focused on crime and community safety. Through our software, we provide tools for city and national governments to **predict, prevent, and respond** to criminal activity.

### 🔧 What We Do:
- Ingest public statistical data (population, density, crime trends)
- Generate **risk ratings** for locations (e.g., “Coordinates X,Y have risk rating Z”)
- Offer **cloud-based software** with on-site hosting for large cities like Los Angeles

### 🔒 Privacy & Security:
- **Anonymization** of suspect and resident data
- Data stored locally with cities, never accessed directly by CrimeData Inc
- Privacy protection to **prevent profiling**

### 🧑‍🤝‍🧑 Stakeholders:
- **City residents** – their data powers the system
- **City councils** – our direct customers
- **National regulators** – for compliance oversight

---

## 🎯 1. Objective and Key Result (OKR)

**OKR**: Ensure crime risk assessments are **free from racial profiling** while maintaining **accuracy and fairness**

### ⚖️ Why This Matters:
- **Ethical & legal responsibility** to avoid bias
- Potential backlash could threaten **government contracts**
- Software must avoid bias based on **race, gender, or age**

🧠 **Insight**: Young unemployed men statistically have higher criminal activity rates (RAND, 2023), but this must be contextualized to avoid unjust profiling.

---

## 📊 2. Metrics & Experimentation

### 🎓 Key Metric:
- **Community involvement** and **feedback** after pilot deployments

#### 🧪 Survey Questions:
1. "Do you believe unjust arrests have happened because of Crime Data Inc?"
2. "Do you believe that Crime Data Inc is having a positive effect in your community?"

Survey will use **random sampling** to minimize error ([Ponto, 2015](https://pubmed.ncbi.nlm.nih.gov/26649250/)).

### ⚖️ Arrest Distribution Metric:
Track **arrests in wealthy ZIP codes** vs. **Opportunity Zones** (federally designated low-income areas).  
> A skew toward Opportunity Zones may indicate systemic bias.

---

## ⚠️ 3. Ethical Impact(s)/Issue(s)

| **Stakeholder**   | **Financial Risk** | **Privacy Risk** | **Conflict of Interest** |
|------------------|--------------------|------------------|--------------------------|
| City Customer    | Mid                | Low              | High                     |
| Residents        | Mid                | High             | Low                      |
| Company (CDI)    | High               | Low              | High                     |

### 🧩 Key Issues:
- **Privacy risk** for residents due to data collection  
- **Financial/legal risk** for CDI from wrongful arrest lawsuits  
- **Conflict of interest** with DA's office using our data in prosecutions

**Case Reference**: *Herrera v. Raoul* – highlighted concerns around using predictive policing as probable cause.

---

## 🛡️ 4. Ethical Safeguards

### 1. 📋 Bias Mitigation Audits
- Implement **bias detection algorithms**
- Audit usage **twice a year** with trusted **3rd-party firms**
- Monitor queries for **location clustering abuse**

> *Audit firm must be community-trusted or community-based.*

### 2. 📉 Maintain <10% False Positive Rate
- Train a **classification model** to:
  - Predict crime
  - Control for racial/gender bias
- Continuous improvement to meet accuracy thresholds

### 3. 🧠 Independent Expert Panel
- **Lawyer** – for legal compliance
- **Pastor** – ethical/community voice
- **Mathematicians/Computer Scientists** – technical review

> Inspired by the **Belmont Report (1979)** — encourages **diverse perspectives** in ethical evaluation.

---

## 📚 References

1. [ACM Code of Ethics](https://www.acm.org/binaries/content/assets/about/acm-code-of-ethics-booklet.pdf) – Association for Computing Machinery  
2. [RAND Study (2023)](https://www.rand.org/news/press/2023/11/08.html) – Unemployed young men & criminal records  
3. Ponto, J. (2015). [Understanding and Evaluating Survey Research](https://pubmed.ncbi.nlm.nih.gov/26649250/) – *Journal of Advanced Practice in Oncology*  
4. *Herrera v. Raoul*, No. 23-1793 – U.S. Court of Appeals for the Seventh Circuit  
5. The Belmont Report (1979) – [Ethical Principles for Human Research](https://www.hhs.gov/ohrp/regulations-and-policy/belmont-report/index.html)

---

