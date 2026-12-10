# 🏥 Zero-Shot Prompts for Hospital Operations

### Applying Prompt Engineering to Real-World Healthcare Management Tasks

![Course](https://img.shields.io/badge/Course-Prompt%20Engineering-blue)
![Programme](https://img.shields.io/badge/Programme-MBA%20Healthcare-purple)
![CLO](https://img.shields.io/badge/CLO02-Zero--Shot%20Prompting-success)
![Focus](https://img.shields.io/badge/Domain-Hospital%20Operations-teal)

**📚 Course:** Prompt Engineering, AI & ML  
**🏫 Institution:** Chitkara Business School, Chitkara University  
**📅 Practical:** Day 1  
**👤 Author:** Ms. Vedika
[Zero_Shot_Prompt_Log .xlsx](https://github.com/user-attachments/files/36117782/Zero_Shot_Prompt_Log.xlsx)


---

## 🎯 Project Overview

This project demonstrates how **Zero-Shot Prompting** can be applied to common hospital operations and healthcare-management tasks.

A zero-shot prompt instructs an AI model to perform a task without providing prior examples. The quality of the response depends on how clearly the task, context, expected output, and limitations are defined.

I experimented with two approaches:

- **Weak prompts:** Short, general instructions with limited context.
- **Strong prompts:** Structured instructions using the R-T-C-F-C framework.

The objective was to understand how better prompt design can produce more relevant, structured, accurate, and practical AI responses for hospital environments.

## 🧠 Prompt Design Framework: R-T-C-F-C

I used the following five elements to structure stronger prompts:

| Element | Meaning | Purpose |
|---|---|---|
| **R – Role** | Assign an AI role | Establish relevant expertise |
| **T – Task** | Define the task | Make the expected action clear |
| **C – Context** | Provide background | Make the response relevant to healthcare |
| **F – Format** | Specify output structure | Make responses easy to understand and use |
| **C – Constraints** | Set boundaries | Reduce assumptions and unsupported information |

## 🏥 The Five Healthcare Use Cases

The project explores five practical tasks relevant to hospital administration and patient experience.

| No. | Task | Healthcare Application |
|---|---|---|
| 01 | Explain Bed Occupancy Rate | Hospital capacity and resource utilisation |
| 02 | Summarise a NABH News Paragraph | Healthcare quality and accreditation awareness |
| 03 | Classify a Patient Complaint | Patient experience and grievance management |
| 04 | Translate a Pre-Surgery Fasting Instruction | Patient communication and accessibility |
| 05 | Draft an Email to TPA for a Delayed Claim | Health insurance and administrative coordination |

## ⭐ Best Prompt Example

**Use Case: Translating Pre-Surgery Fasting Instructions**

> You are a Nurse Educator at Sunrise Multispeciality Hospital, a 300-bed NABH-accredited private hospital in Mohali, Punjab.
>
> **Task:** Translate the pre-surgery fasting instruction below into simple spoken Hindi AND simple spoken Punjabi (Gurmukhi), then back-translate both into English so I can check meaning.
>
> **Context:** Adult patient, elective surgery tomorrow at 8:00 AM; last meal tonight at 12:00 midnight; sips of water allowed until 6:00 AM; no milk, tea with milk, or juice after midnight.
>
> **Format:** Three numbered blocks — Hindi, Punjabi, Back-translation — maximum 80 words each.
>
> **Constraints:** Class 6 reading level; no medical advice beyond this instruction; do not add drugs or timings I did not give; if unsure, say so.

**Why this prompt is effective:**
- Assigns a relevant healthcare role.
- Defines the translation task clearly.
- Includes specific patient and hospital context.
- Specifies the required languages and output structure.
- Sets safety and accuracy constraints.

*Important: Clinical instructions must be approved by the treating clinical team. AI-generated translations should be checked by a competent human before being shared with patients.*

## 📊 Prompt Evaluation

Each task is evaluated by comparing the output generated using a weak prompt against the output generated using a structured prompt.

| Task | Weak Score | Strong Score |
|---|---:|---:|
| Explain Bed Occupancy Rate | 2 | 5 |
| Summarise a NABH News Paragraph | 2 | 5 |
| Classify a Patient Complaint | 2 | 5 |
| Translate a Fasting Instruction | 2 | 5 |
| Email TPA About a Delayed Claim | 2 | 5 |
| **Average** | **2.0** | **5.0** |

**Scoring scale:**
- 1 – Poor
- 2 – Needs major improvement
- 3 – Average
- 4 – Good
- 5 – Excellent

Scores and averages will be entered after testing both prompts under comparable conditions. They are not assumed or fabricated.

## 📁 Repository Structure

```text
zero-shot-prompts-hospital-ops/
│
├── README.md
│
├── prompts.md
│
├── Zero_Shot_Prompt_Log.xlsx
│
└── outputs/
    └── README.md
```

| File | Description |
|---|---|
| `README.md` (https://github.com/nidhika1/zero-shot-prompts-hospital-ops/edit/main/README.md)| Project overview, framework, use cases and learning outcomes |
| `prompts.md`(https://github.com/user-attachments/files/36118292/Five.Strong.Zero-Shot.Prompts.for.Hospital.Operations.docx)| Collection of five reusable strong prompts |
| `[Zero_Shot_Prompt_Log .xlsx](https://github.com/user-attachments/files/36117792/Zero_Shot_Prompt_Log.xlsx)` | Weak vs. strong prompt comparison and evaluation log |

## 💡 Key Learnings

Through this practical exercise, I learned that:

1. A one-line prompt often produces a generic response.
2. Assigning a specific role helps establish the right response perspective.
3. Clear task instructions reduce ambiguity.
4. Local hospital context makes AI responses more relevant to healthcare operations.
5. Specifying the output format improves readability and usability.
6. Constraints help reduce unsupported assumptions and inappropriate promises.
7. Human verification remains essential, especially for clinical communication and patient-facing instructions.

### 🔐 Responsible AI & Data Privacy

Healthcare information is sensitive. I will never paste identifiable patient information, UHID, Aadhaar, ABHA numbers, or confidential hospital records into a public AI chatbot.

AI-generated clinical or patient-facing content must be reviewed by an appropriate healthcare professional before use.

## 🛠️ Tools Used

- **ChatGPT / Claude:** AI-assisted prompt testing (specify the tools actually used).
- **Microsoft Excel:** Prompt logging and comparative evaluation.
- **GitHub:** Project documentation and portfolio management.

## 🎓 Skills Demonstrated

- Zero-Shot Prompt Engineering
- R-T-C-F-C Prompt Design
- Healthcare Communication
- Hospital Operations Awareness
- Patient Experience Management
- Prompt Testing and Evaluation
- Responsible AI and Data Privacy
- CLO02 – Prompt Engineering Practical

## 🚀 Conclusion

This exercise helped me understand that effective AI interaction is not just about asking questions; it is about giving clear instructions, relevant context, defined output expectations, and appropriate boundaries.

As a future healthcare manager, I see structured prompting as a useful skill for improving administrative communication, supporting operational workflows, and making healthcare information more accessible.

---

**📌 Academic Project | MBA Healthcare | Chitkara Business School**

*Learning to apply AI responsibly in healthcare management.*
# 🏥 Zero-Shot Prompts for Hospital Operations

### Applying Prompt Engineering to Real-World Healthcare Management Tasks

![Course](https://img.shields.io/badge/Course-Prompt%20Engineering-blue)
![Programme](https://img.shields.io/badge/Programme-MBA%20Healthcare-purple)
![CLO](https://img.shields.io/badge/CLO02-Zero--Shot%20Prompting-success)
![Focus](https://img.shields.io/badge/Domain-Hospital%20Operations-teal)

**📚 Course:** Prompt Engineering, AI & ML  
**🏫 Institution:** Chitkara Business School, Chitkara University  
**📅 Practical:** Day 1  
**👤 Author:** Ms. NIDHIKA 
[Zero_Shot_Prompt_Log .xlsx](https://github.com/user-attachments/files/36117782/Zero_Shot_Prompt_Log.xlsx)


---

## 🎯 Project Overview

This project demonstrates how **Zero-Shot Prompting** can be applied to common hospital operations and healthcare-management tasks.

A zero-shot prompt instructs an AI model to perform a task without providing prior examples. The quality of the response depends on how clearly the task, context, expected output, and limitations are defined.

I experimented with two approaches:

- **Weak prompts:** Short, general instructions with limited context.
- **Strong prompts:** Structured instructions using the R-T-C-F-C framework.

The objective was to understand how better prompt design can produce more relevant, structured, accurate, and practical AI responses for hospital environments.

## 🧠 Prompt Design Framework: R-T-C-F-C

I used the following five elements to structure stronger prompts:

| Element | Meaning | Purpose |
|---|---|---|
| **R – Role** | Assign an AI role | Establish relevant expertise |
| **T – Task** | Define the task | Make the expected action clear |
| **C – Context** | Provide background | Make the response relevant to healthcare |
| **F – Format** | Specify output structure | Make responses easy to understand and use |
| **C – Constraints** | Set boundaries | Reduce assumptions and unsupported information |

## 🏥 The Five Healthcare Use Cases

The project explores five practical tasks relevant to hospital administration and patient experience.

| No. | Task | Healthcare Application |
|---|---|---|
| 01 | Explain Bed Occupancy Rate | Hospital capacity and resource utilisation |
| 02 | Summarise a NABH News Paragraph | Healthcare quality and accreditation awareness |
| 03 | Classify a Patient Complaint | Patient experience and grievance management |
| 04 | Translate a Pre-Surgery Fasting Instruction | Patient communication and accessibility |
| 05 | Draft an Email to TPA for a Delayed Claim | Health insurance and administrative coordination |

## ⭐ Best Prompt Example

**Use Case: Translating Pre-Surgery Fasting Instructions**

> You are a Nurse Educator at Sunrise Multispeciality Hospital, a 300-bed NABH-accredited private hospital in Mohali, Punjab.
>
> **Task:** Translate the pre-surgery fasting instruction below into simple spoken Hindi AND simple spoken Punjabi (Gurmukhi), then back-translate both into English so I can check meaning.
>
> **Context:** Adult patient, elective surgery tomorrow at 8:00 AM; last meal tonight at 12:00 midnight; sips of water allowed until 6:00 AM; no milk, tea with milk, or juice after midnight.
>
> **Format:** Three numbered blocks — Hindi, Punjabi, Back-translation — maximum 80 words each.
>
> **Constraints:** Class 6 reading level; no medical advice beyond this instruction; do not add drugs or timings I did not give; if unsure, say so.

**Why this prompt is effective:**
- Assigns a relevant healthcare role.
- Defines the translation task clearly.
- Includes specific patient and hospital context.
- Specifies the required languages and output structure.
- Sets safety and accuracy constraints.

*Important: Clinical instructions must be approved by the treating clinical team. AI-generated translations should be checked by a competent human before being shared with patients.*

## 📊 Prompt Evaluation

Each task is evaluated by comparing the output generated using a weak prompt against the output generated using a structured prompt.

| Task | Weak Score | Strong Score |
|---|---:|---:|
| Explain Bed Occupancy Rate | 2 | 5 |
| Summarise a NABH News Paragraph | 2 | 5 |
| Classify a Patient Complaint | 2 | 5 |
| Translate a Fasting Instruction | 2 | 5 |
| Email TPA About a Delayed Claim | 2 | 5 |
| **Average** | **2.0** | **5.0** |

**Scoring scale:**
- 1 – Poor
- 2 – Needs major improvement
- 3 – Average
- 4 – Good
- 5 – Excellent

Scores and averages will be entered after testing both prompts under comparable conditions. They are not assumed or fabricated.

## 📁 Repository Structure

```text
zero-shot-prompts-hospital-ops/
│
├── README.md
│
├── prompts.md
│
├── Zero_Shot_Prompt_Log.xlsx
│
└── outputs/
    └── README.md
```

| File | Description |
|---|---|
| `README.md` (https://github.com/nidhika1/zero-shot-prompts-hospital-ops/edit/main/README.md)| Project overview, framework, use cases and learning outcomes |
| `prompts.md`(https://github.com/user-attachments/files/36118292/Five.Strong.Zero-Shot.Prompts.for.Hospital.Operations.docx)| Collection of five reusable strong prompts |
| `[Zero_Shot_Prompt_Log .xlsx](https://github.com/user-attachments/files/36117792/Zero_Shot_Prompt_Log.xlsx)` | Weak vs. strong prompt comparison and evaluation log |

## 💡 Key Learnings

Through this practical exercise, I learned that:

1. A one-line prompt often produces a generic response.
2. Assigning a specific role helps establish the right response perspective.
3. Clear task instructions reduce ambiguity.
4. Local hospital context makes AI responses more relevant to healthcare operations.
5. Specifying the output format improves readability and usability.
6. Constraints help reduce unsupported assumptions and inappropriate promises.
7. Human verification remains essential, especially for clinical communication and patient-facing instructions.

### 🔐 Responsible AI & Data Privacy

Healthcare information is sensitive. I will never paste identifiable patient information, UHID, Aadhaar, ABHA numbers, or confidential hospital records into a public AI chatbot.

AI-generated clinical or patient-facing content must be reviewed by an appropriate healthcare professional before use.

## 🛠️ Tools Used

- **ChatGPT / Claude:** AI-assisted prompt testing (specify the tools actually used).
- **Microsoft Excel:** Prompt logging and comparative evaluation.
- **GitHub:** Project documentation and portfolio management.

## 🎓 Skills Demonstrated

- Zero-Shot Prompt Engineering
- R-T-C-F-C Prompt Design
- Healthcare Communication
- Hospital Operations Awareness
- Patient Experience Management
- Prompt Testing and Evaluation
- Responsible AI and Data Privacy
- CLO02 – Prompt Engineering Practical

## 🚀 Conclusion

This exercise helped me understand that effective AI interaction is not just about asking questions; it is about giving clear instructions, relevant context, defined output expectations, and appropriate boundaries.

As a future healthcare manager, I see structured prompting as a useful skill for improving administrative communication, supporting operational workflows, and making healthcare information more accessible.

---

**📌 Academic Project | MBA Healthcare | Chitkara Business School**

*Learning to apply AI responsibly in healthcare management.*
