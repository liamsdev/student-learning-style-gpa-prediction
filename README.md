# 🎓 Student Learning Style & GPA Prediction

> Classifies student learning styles and predicts GPA from a study-habits survey. Team ML project deployed with Streamlit.

Final project for the Machine Learning course at Universitas Atma Jaya Yogyakarta, built by
**William Luvianus** and **Selly Monica**.

We ran an anonymous survey on students' study habits, learning environment and use of technology, then built two models:

| Model | Task | Output |
|---|---|---|
| Classification | Learning style | Visual, auditory, reading/writing or kinesthetic |
| Regression | Academic performance | Predicted GPA |

Both models are served in a **Streamlit** app where a student fills in a short form and gets instant results.

## Workflow
1. Survey design and data collection
2. Cleaning, encoding and exploratory data analysis
3. Model comparison and selection for each task
4. Export of the best models and deployment with Streamlit

> 🔒 The raw survey responses are **not included** in this repository to protect respondents' privacy.

## Tech
Python · Pandas · NumPy · scikit-learn · SciPy · Matplotlib · Seaborn · Streamlit

## Run locally

```bash
pip install -r requirements.txt
streamlit run MainStreamlit_William_Luvianus_Selly_Monica.py
```

---

<sub>Built by [William Luvianus](https://liamsdev.github.io) · Informatics @ Universitas Atma Jaya Yogyakarta</sub>
