# 📰 NewsTrace – Media Intelligence and Journalist Profiling System

## 🚀 Overview
**NewsTrace** is a real-time intelligence system designed to map and analyze journalists across media outlets.  
It autonomously detects and extracts publicly available journalist profiles from any news organization’s website and visualizes their ecosystem — providing insights into newsroom structure, affiliations, and focus areas.

## 🎯 Objectives
Given the name of a media outlet, the system should:
1. Detect its official website automatically.  
2. Extract at least 30 journalist profiles (name, section, articles, contact/social links).  
3. Display results in a clean dashboard or CSV format.

## 🧩 Tech Stack
| Component | Suggested Tools |
|------------|-----------------|
| Backend | Python (FastAPI / Flask) |
| Web Scraping | BeautifulSoup, Requests, Selenium |
| NLP | spaCy / NLTK |
| Database | Neo4j / MongoDB / PostgreSQL |
| Visualization | Plotly, NetworkX, D3.js |
| Frontend (optional) | React.js / Streamlit |

## ⚙️ Stages Overview
1. **Stage 0 – Website Detection**
2. **Stage 1 – Journalist Ecosystem Extraction**
3. **Stage 2 – Intelligence Layer**
4. **Stage 3 – Network Analysis**
5. **Stage 4 – Visualization Dashboard**

## ⚖️ Ethical Guidelines
- Only public data is accessed.
- No private or restricted information.
- No LLMs or journalism APIs.

## 📜 License
MIT License
