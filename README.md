# NLP-Based Physician Notetaker

This project automatically analyzes physician–patient conversations to extract medical information, identify patient sentiment, and generate structured clinical documentation.

The goal of this project is to keep the system simple, safe, and explainable while handling medical conversations without guessing or hallucinating information.

---

## Features

- Extract symptoms, diagnosis, and treatments from conversations
- Analyze patient sentiment and intent
- Generate SOAP notes (Subjective, Objective, Assessment, Plan)
- Extract important medical keywords
- Safely handle missing or unclear medical data

---

## Requirements

- Python 3.8 or higher
- Jupyter Notebook

---

## How to Run

1. Open `physician_notetaker.ipynb`
2. Run all cells from top to bottom
3. The notebook will process the transcript and generate structured outputs

No additional setup or training is required.

---

## Output

The system generates:

- A medical summary including symptoms, diagnosis, treatment, and prognosis
- Patient sentiment and intent (for example: Anxious, Neutral, Reassured)
- SOAP notes:
  - Subjective
  - Objective
  - Assessment
  - Plan
- Key medical phrases extracted from the conversation

---

## Files

- `physician_notetaker.ipynb` – Main notebook containing the complete implementation
- `transcript.txt` – Sample physician–patient conversation

> Note: Rule-based NLP patterns and keyword logic are defined directly inside the notebook for simplicity.

---

## Design Decisions & Technical Questions

### Q1. How would you handle ambiguous or missing medical data in the transcript?

**Answer:**  
To handle ambiguous or missing medical data, I follow a safe and non-guessing approach. Medical information is extracted only when it is clearly mentioned in the transcript. If a symptom, diagnosis, or treatment is not stated properly, it is marked as **"Unknown"** or left empty instead of assuming anything.

I prefer leaving data missing rather than adding incorrect medical details. This makes the system safer and easier for doctors or humans to review later if required.

---

### Q2. What pre-trained NLP models would you use for medical summarization?

**Answer:**  
In this project, medical summarization is handled using a rule-based and keyword-driven approach to keep the output simple and easy to understand.

For a more advanced or production-level system, I would use domain-specific models like **ClinicalBERT, BioBERT, or BART fine-tuned on medical data**, as they understand clinical language better. The current approach focuses more on correctness and stability rather than heavy deep learning models.

---

### Q3. How would you fine-tune BERT for medical sentiment detection?

**Answer:**  
To fine-tune BERT for medical sentiment detection, I would collect healthcare-related conversations, mainly patient statements, and label them with sentiments such as **Anxious, Neutral, or Reassured**.

The model would be trained to focus only on patient emotions and ignore doctor responses. In this project, sentiment detection is implemented using a rule-based keyword approach, which is simpler and more explainable, but BERT fine-tuning can be added later if needed.

---

### Q4. What datasets would you use for training a healthcare-specific sentiment model?

**Answer:**  
Datasets such as **MIMIC-III / MIMIC-IV**, **i2b2 / n2c2**, and medical transcription datasets can be used for training healthcare sentiment models. If real patient data is limited, synthetic medical conversations can also be created to improve coverage while keeping privacy concerns in mind.

---

### Q5. How would you train an NLP model to map medical transcripts into SOAP format?

**Answer:**  
SOAP note generation can be treated as a structured mapping task. Patient statements are mapped to the **Subjective** section, physical examination findings go into **Objective**, diagnoses into **Assessment**, and treatments or follow-up plans into **Plan**.

In this project, SOAP notes are generated using rule-based logic, which keeps the output consistent and easy to verify.

---

### Q6. What rule-based or deep-learning techniques would improve the accuracy of SOAP note generation?

**Answer:**  
A hybrid approach works best. Rule-based methods help maintain structure and medical safety, while deep-learning models help with understanding complex language. Using both together can reduce mistakes and avoid hallucinated medical information.

---

## Notes

- This system uses a **rule-based NLP approach** for clarity and safety
- Medical information is never guessed or fabricated
- The design allows easy extension with machine learning models in the future
