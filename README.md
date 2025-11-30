# Physician Notetaker — Setup Instructions

# Environment Setup (Windows — Anaconda recommended)

1. "Create and activate environment"
```bash
conda create -n physician-nlp python=3.9 -y
conda activate physician-nlp
```

2. "Install core packages"
```bash
conda install -c conda-forge spacy notebook jupyterlab numpy pandas -y
```

3. "Install additional Python packages"
```bash
pip install transformers torch sentence-transformers scikit-learn
```

4. "Download spaCy English model"
```bash
python -m spacy download en_core_web_sm
```

---

# Run Instructions

1. Activate the environment:
```bash
conda activate physician-nlp
```

2. Start Jupyter Notebook:
```bash
jupyter notebook
```
(or use `jupyter lab`)

3. Open `Physician_Notetaker.ipynb` in the browser.

4. Run the cells from top to bottom (Shift + Enter).

5. After execution, the following files will be generated in the working directory:
   - `structured_summary.json`
   - `sentiment_intent.json`
   - `soap_note.json`
   - `keywords.json`

---

# Troubleshooting

- "`'jupyter' is not recognized`" → install Jupyter in your environment:
```bash
conda install -c conda-forge notebook
```
- "MKL / NumPy errors" → run:
```bash
conda install mkl mkl-service -y
conda install --force-reinstall numpy -y
```
- "spaCy model missing" → run:
```bash
python -m spacy download en_core_web_sm
```
# Below are the answers for the question asked.


# 1. How would you handle ambiguous or missing medical data in the transcript?

In this project, ambiguous or missing medical information is handled by extracting only what is explicitly stated in the transcript and marking anything unclear as “Not mentioned” rather than guessing. The system relies on rule-based filtering and confidence scores from NER models to avoid adding incorrect diagnoses or symptoms. If a detail such as prognosis, dates, or emotional effects is not clearly expressed in the dialogue, the summarizer simply leaves it empty or labels it as unknown. This ensures that all structured outputs—like the JSON summary and SOAP note—remain accurate, factual, and clinically safe.

# 2. What pre-trained NLP models would you use for medical summarization?

For this assignment, models like spaCy (with medical terminology patterns) and HuggingFace transformer-based NER models are suitable because they accurately extract symptoms, diagnoses, treatments, and patient history from conversational text. Clinical models such as BioBERT, ClinicalBERT, or scispaCy can also be used to improve the extraction of medical phrases and terminology. For generating structured summaries, encoder–decoder models like T5 or BART can be fine-tuned to convert raw conversations into organized medical reports when needed.

# 3. How would you fine-tune BERT for medical sentiment detection?

Fine-tuning BERT for medical sentiment involves training it on patient sentences labeled with categories required by the assignment—such as Anxious, Neutral, and Reassured. The model is trained using patient dialogue examples, allowing it to learn patterns such as worry, relief, or symptom reporting. Clinical variants like ClinicalBERT work especially well because they already understand healthcare language. After fine-tuning, the model can classify each patient utterance in the transcript and generate the sentiment_intent.json output used in this project.

# 4. What datasets would you use for training a healthcare-specific sentiment model?

Suitable datasets include de-identified patient–doctor conversations, patient portal messages, and medical forum discussions where individuals express worries, pain, uncertainty, or reassurance. Additional training data can be generated from health-related Reddit posts or medication reviews, which often contain clear emotional cues. These datasets provide realistic patient language, helping BERT correctly detect anxiety or reassurance in clinical conversations—exactly what is required in this assignment.

# 5. How would you train an NLP model to map medical transcripts into SOAP format?

In this project, I mapped transcripts into SOAP notes using a rule-based pipeline. If I wanted to train a model, I’d collect sample transcripts with SOAP annotations, clean and label the data, and fine-tune a seq2seq model like T5 or BART. The model would learn to generate Subjective, Objective, Assessment, and Plan directly from text. This way, the system could automatically handle longer or more varied transcripts.

# 6. What rule-based or deep-learning techniques would improve the accuracy of SOAP note generation?

Right now, I used simple rules and keyword matching with spaCy. To improve accuracy, I’d add medical NER models (like scispaCy or Med7) to capture clinical terms better, and use ontology mapping to normalize phrases (e.g., “backache” → “back pain”). On the deep-learning side, domain-specific models like ClinicalBERT or MedT5 could improve understanding of medical language, while combining rules + deep learning would give both reliability and flexibility.

# **Expected Outputs**
# 1. structured_summary.json
{
  "Patient_Name": "Janet Jones",
  "Symptoms": [
    "Neck pain",
    "Back pain",
    "Head impact"
  ],
  "Diagnosis": "Whiplash injury",
  "Treatment": [
    "10 physiotherapy sessions",
    "Painkillers"
  ],
  "Current_Status": "Occasional backache",
  "Prognosis": "Full recovery expected within six months"
}

# 2.sentiment_intent.json
{
  "Sentiment": "Reassured",
  "Intent": "Reporting symptoms"
}

# 3.soap_note.json
{
  "Subjective": {
    "Chief_Complaint": "Neck and back pain",
    "History_of_Present_Illness": "Patient had a car accident, experienced pain for four weeks, now occasional back pain."
  },
  "Objective": {
    "Physical_Exam": "Full range of motion in cervical and lumbar spine, no tenderness.",
    "Observations": "Patient appears in normal health, normal gait."
  },
  "Assessment": {
    "Diagnosis": "Whiplash injury and lower back strain",
    "Severity": "Mild, improving"
  },
  "Plan": {
    "Treatment": "Continue physiotherapy as needed, use analgesics for pain relief.",
    "Follow_Up": "Patient to return if pain worsens or persists beyond six months."
  }
}
