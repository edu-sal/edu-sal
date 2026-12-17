# Eduardo Salgado-Liceaga

I use Python to build dashboards that explain changes in manufacturing costs. I’m working toward a career in production planning and inventory management.

When monthly spending went up, did we produce more, spend more per kilogram, or both? I built two dashboards with AI assistance to help teams at a tanning plant and a retanning plant answer that question.

I specialize in applied statistics and minor in mathematics. In my undergraduate research, I study how bias in decision systems affects evaluation metrics and whether constrained optimization can reduce that bias while maintaining similar performance.

I plan to pursue a master’s in industrial engineering. I’d love to hear from planners and analysts who use anomaly detection to spot unusual orders and decide when to adjust a production schedule.

[Manufacturing dashboard demo](https://github.com/edu-sal/costos-dashboard) · [LinkedIn](https://www.linkedin.com/in/edu-sal/) · [Eduardo Salgado Resume (PDF, January 2027)](https://github.com/edu-sal/edu-sal/blob/main/Eduardo_Salgado_Liceaga_Resume.pdf)

## Manufacturing cost analysis

### Data Science Intern

**Curfimex S.A. de C.V. · León, Guanajuato, Mexico · May 2026 - Aug 2026**

- Developed two AI-assisted Python apps with Dash and Plotly for the tanning and retanning plants. Built DMC MultiSelect filters to compare costs by customer and lot across about 225 tanning records and 60 retanning loads.
- Identified chemicals and water as the main drivers of a 9% rise in tanning cost per kilogram from July to August. Prepared monthly Excel reports tracking ice and water use per kilogram, up 42% and 5%, respectively.
- Reported a 14% rise in a chrome tanning agent’s unit price from May to August using quantity-weighted monthly averages. Calculated its share of tanning costs at 13% for July and August combined.
- Quantified July–August declines per kg in tanning fixed costs (8%) and retanning maintenance allocations (15%).
- Analyzed customer-level financial adjustments for July and August. Traced 56% of tanning adjustment costs to three customers and 88% of the absolute value of retanning adjustments to one customer.
- Presented heat maps, bar charts and donut charts to stakeholders at both plants. Demonstrated through Pareto analysis that 20% of tanning chemicals and 25% of retanning chemicals made up about 80% of each plant’s chemical costs.

### Tanning dashboard

I compare cost per kilogram across months and lots. A rise in chemical spending can reflect a higher price, greater use, or both. I check the quantity-weighted unit price alongside consumption per kilogram to tell those changes apart.

### Retanning dashboard

I compare loads by customer and lot, then use heat maps to find unusually large adjustments. I separate maintenance costs allocated to a load from purchases recorded that month so the two measures don’t get confused.

### How I check the numbers

I use Codex to help write code. I want to be able to sit down with someone, open a spreadsheet and explain exactly where a number came from.

Try it with the [synthetic demo](https://github.com/edu-sal/costos-dashboard). Pick one of the 72 fictional batches and export the records to Excel. If a batch appears on three expense lines, the [calculation](https://github.com/edu-sal/costos-dashboard/blob/main/analysis.py) adds all three expenses but counts the weight once. The [tests](https://github.com/edu-sal/costos-dashboard/blob/main/tests/test_analysis.py) show how to check it by hand.

## Education

American University, College of Arts and Sciences · Expected May 2027

Bachelor of Science in Statistics · Applied Statistics specialization, Mathematics minor · GPA 3.91

**Selected coursework** · Introduction to Data Mining, Advanced Machine Learning, Neural Networks and Deep Learning, Database and AI, Numerical Linear Algebra, Introduction to Mathematical Statistics and Introduction to Stochastic Processes.

## Research and project experience

### Undergraduate Research Assistant

**American University, Kogod School of Business · Jan 2027 – Present**

*January 2027 research plan*

- Design an AI project in production planning to compare packaging schedules for products on one line.
- Specify SQL queries to assess line capacity, changeover times and batch sizes. Outline how semantic search in a vector database can identify similar production delays.

[Manufacturing dataset](https://data.mendeley.com/datasets/wt4s58xwj3/4)

### Undergraduate Research Assistant

**American University, Department of Mathematics and Statistics · May 2026 - Present**

- Investigate popularity bias in movie recommendations for 942 viewers by comparing how often films in each popularity decile appear in ranked lists.
- Evaluate training penalties and post-training reranking across five matched runs. Use constrained optimization to reduce popularity bias with a target of retaining at least 99% of baseline ranking quality on validation data.
- Assess changes in ranking quality and film exposure on test data using paired bootstrap confidence intervals. Apply an exploratory statistical test to compare viewer-level gains and losses in exposure to less popular films.

### FoodBridge, George Hacks at George Washington University

**Business and Presentation Contributor · Apr 2026**

- Refined the business concept for an AI-assisted meal planner with two software engineering teammates.
- Addressed judges’ questions and clarified the business rationale for FoodBridge during the team pitch. Placed first in the United Nations & FAO track.

[FoodBridge submission](https://devpost.com/software/food-bridge-isqzu0) · [Team repository](https://github.com/damianleng/food-bridge)

### Goldman Sachs Case Competition

**Team Lead (Student Case Competition) · Apr 2026**

- Led a five-person team in proposing an asset allocation for a fictional $2.4 billion university endowment. Built consensus on how to balance liquidity needs, return targets and ethical divestment requirements.

## Skills and interests

- **Programming languages** — Python, R, SQL
- **Tools** — Plotly, DMC, Pandas, NumPy, Scikit-learn, PyTorch, Matplotlib, Excel, DB Browser for SQLite, VS Code, Jupyter, Git, GitHub
- **Methods** — Supervised and unsupervised learning, deep learning, neural networks, cross-validation, dimensionality reduction and hyperparameter optimization
- **Interests** — Production systems, inventory management, constrained optimization and anomaly detection

<p>
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/python/python-original.svg" width="32" height="32" alt="Python" title="Python">&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/pandas/pandas-original.svg" width="32" height="32" alt="pandas" title="pandas">&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/numpy/numpy-original.svg" width="32" height="32" alt="NumPy" title="NumPy">&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/scikitlearn/scikitlearn-original.svg" width="32" height="32" alt="scikit-learn" title="scikit-learn">&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/pytorch/pytorch-original.svg" width="32" height="32" alt="PyTorch" title="PyTorch">&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/matplotlib/matplotlib-original.svg" width="32" height="32" alt="Matplotlib" title="Matplotlib">&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/sqlite/sqlite-original.svg" width="32" height="32" alt="SQLite" title="SQLite">&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/jupyter/jupyter-original.svg" width="32" height="32" alt="Jupyter" title="Jupyter">&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/git/git-original.svg" width="32" height="32" alt="Git" title="Git">
</p>
