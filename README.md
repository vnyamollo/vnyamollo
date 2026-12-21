## Hi, I'm Vincent 👋

I'm a Ph.D. student in Transportation Engineering at [Worcester Polytechnic Institute](https://www.wpi.edu), working at the intersection of transportation engineering, artificial intelligence, and data science. My research interests include equitable transportation, transit network design, transportation resilience, and urban mobility.

🌐 [Website](https://vnyamollo.github.io/) · 🎓 [Google Scholar](https://scholar.google.com/citations?user=xL3EShAAAAAJ) · 💼 [LinkedIn](https://www.linkedin.com/in/vnyamollo) · ✉️ [Email](mailto:vonyamollo@wpi.edu)

---

### 🔬 Current research: NLP and LLM for Transit Network Redesign

**[TRACE:](https://github.com/vnyamollo/TRACE)**
A Transit Network Redesign Communication Tool *(2026 - ongoing)*
- A [chatbot](https://vnyamollo-trace.hf.space) that combines multicriteria routing with a large language model (LLM) to explain how individual trips may change under a proposed network relative to the existing network.
- Consists of three stages: (1) trip information input and validation, (2) route search and ranking, and (3) LLM for comparing the routes and explainng the changes. 
- Evaluated on Worcester Regional Transit Authority (WRTA) transit network.
- Developed a [remix like tool](https://github.com/vnyamollo/Network-redesign-communication) for user study to assess users perception of the tool. 

**[Comment Compass:](https://github.com/vnyamollo/Comment-Compass)**
 LLM-Based Extraction of Transit Service Requests from Public Comments ·  (*Fall 2026 – ongoing*)
- Project page · Live dashboard: 7,196 unstructured public comments turned into 10,228 typed, place-linked requests, validated against 98 hand-coded comments
- Classifying public comments to transit agencies into a hierarchical taxonomy
- LLM-based information extraction: pulling the request type and the place it refers to out of free-text comments (text classification, NER)
- Comparing fine-tuned local models with GPT-style API models, evaluated against manually annotated data
- Distinguishing Semantic Novelty from Domain Shift in Transportation Feedback · CS 554 NLP, WPI · Fall 2026 – ongoing
- Cross-platform learning: adding Reddit transit discussions to small agency datasets, and separating new kinds of requests from shifts between platforms
  
Goal: a domain-specific language model for bus transit agencies that works for comments from any city, not just one

---

### ⭐ Featured projects

**[Stock trading agent](https://github.com/vnyamollo/Stock-trading-agent):**
An LLM agent that trades stock based on evidence-based descions.
- **LLM Fine-Tuning:** Fine-tuned Qwen2.5-1.5B-Instruct using LoRA (PEFT) on its own backtested trading decisions, with loss computed on the final decision JSON.
- **Agent & Tool Integration:** Built a multi-turn agent using Alpaca news, Alpha Vantage RSI and live quotes, and yfinance MACD and historical prices, with Google Drive caching.
- **Trade Execution & Validation:** Implemented robust parsing, order normalization, and safeguards for position limits (1–50 shares), whitelisted symbols, and short selling.
- **Retrieval-Based Memory:** Developed a BM25 memory system that stores trade reflections with code-verified outcomes and retrieves relevant lessons for future decisions.
- **Backtesting & Evaluation:** Conducted point-in-time backtests without look-ahead bias, compared base and fine-tuned models, and evaluated the agent through 594 live paper-trading decision loops using Alpaca.

**[Integrating community requests into public transit network design](https://github.com/vnyamollo/Integrating-community-requests-into-public-transit-network-design-)**: A mixed-integer linear programming approach
- **Optimization Model:** Developed a Mixed-Integer Linear Programming (MILP) model integrating community transit requests with historical ridership demand for transit network design.
- **Case Study:** Evaluated the framework using the 15-node Mandl benchmark network and 1,488 synthetic community requests across 25 origin–destination pairs.
- **Key Findings:** Analyzed how varying request-satisfaction thresholds influence route configurations, historical demand coverage, and total operating time.


<!--
### 📄 Publications
**Journal articles**
- Author, A., & Author, B. (Year). Title. *Journal*, Vol(Issue), pages. [[Paper](link)] [[Code](link)]

**Under review**
- Author, A. (Year). Title. *Journal*. [[Preprint](link)]
-->

---
<!--
### 📂 Projects

| Project | What it does | Area |
|---|---|---|
| [transit-quality-index](https://github.com/YOUR_USERNAME/transit-quality-index) | National composite index of transit system quality | Transit planning |
| [project-two](https://github.com/YOUR_USERNAME/project-two) | Short description | Area |
| [featured-project-one](https://github.com/YOUR_USERNAME/featured-project-one) | Short description | Area |
| [featured-project-two](https://github.com/YOUR_USERNAME/featured-project-two) | Short description | Area |
-->
---

### 🧰 Skills

- **NLP & LLMs:** text classification · LLM-based information extraction · NER · LoRA fine-tuning (Qwen 2.5) · QLoRA · Hugging Face Transformers / PEFT · tool-calling agents · retrieval-augmented generation (BM25)
- **Machine learning:** PyTorch · scikit-learn · XGBoost · TensorFlow/Keras · SHAP · reinforcement learning (MPLight, IDQN)
- **Computer vision:** OpenCV 
- **Programming and Tools:** Python · R (R-studio) · Jupyter · Git/GitHub · Gurobipy · LaTeX · SQL · ArcGIS

### 🎓 Education

- **Ph.D., Transportation Engineering**, Worcester Polytechnic Institute (2026 – present)
- **MS, Industrial and Systems Engineering**, Lamar University, Beaumont, TX
- **Bsc., Mechatronic Engineering**, Dedan Kimathin University, Nyeri, Kenya

---

📬 I'm open to research collaborations in transportation systems and community resilience. 

