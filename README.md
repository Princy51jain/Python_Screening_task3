# Python Screening Task 3: Evaluating Open Source Models for Student Competence Analysis

## 📌 Overview
This repository contains my submission for **Python Screening Task 3**. The objective was to evaluate open source AI models for analyzing student competence in Python learning, focusing on their ability to generate meaningful prompts, identify reasoning gaps, and encourage deeper learning.

The repository contains:
- `research_plan.md` → 2-paragraph research plan
- `README.md` → Setup instructions, reasoning, and submission details

---

## 🎯 Reasoning

### What makes a model suitable?
A suitable model should:
- Understand both **syntax and semantics** of student code
- Detect deeper conceptual misunderstandings
- Generate prompts that **foster reflection** instead of giving solutions
- Be lightweight and cost-effective enough for classroom use

### How to test meaningful prompts?
I would test by giving the model student-written Python programs and checking whether its feedback:
- Points to reasoning gaps (e.g., misuse of recursion or loops)
- Encourages students to explain or rethink their approach
- Avoids revealing the corrected answer directly

### Trade-offs
- **Accuracy vs. Interpretability**: High-performing models (e.g., large LLMs) may generate correct but opaque outputs. Smaller models (e.g., CodeT5) are easier to interpret but may miss subtle reasoning gaps.  
- **Cost vs. Educational Value**: Large models can be expensive to run at scale. A balance is needed between computational cost and the educational richness of feedback.

### Choice of Model
I chose **CodeT5** for evaluation because it is an open-source model trained on large-scale code data, making it suitable for parsing and analyzing Python programs. Its strengths lie in syntactic and structural analysis, while its limitations include lack of built-in pedagogical framing. To adapt it for competence analysis, fine-tuning on educational datasets would be essential.

---

## ✅ Submission Checklist

- [x] Research plan is clear, focused, and well-structured  
- [x] Reasoning is thoughtful and original  
- [x] Includes reasoning answers  
- [x] References/models mentioned properly (CodeBERT, CodeT5, GPT-J, etc.)  

---

## 🚀 Setup / How to Use
1. Clone or download this repository.  
2. Open `research_plan.md` to read the 2-paragraph research plan.  
3. Review `README.md` for reasoning and evaluation criteria.  
