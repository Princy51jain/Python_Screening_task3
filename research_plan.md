# Research Plan: Evaluating Open Source Models for Student Competence Analysis

## Approach
To evaluate open source AI models for high-level student competence analysis, I will begin by surveying freely available NLP and code analysis models such as **CodeBERT**, **CodeT5**, and **OpenAI’s GPT-2/GPT-J style open-source variants**. These models can be tested on student-written Python code to analyze syntax, logic, and structure. The evaluation will focus on whether the models can generate *diagnostic prompts* that highlight reasoning gaps without simply fixing the code. My methodology involves selecting a few representative student solutions to Python exercises and using the models to generate feedback prompts. I will compare their ability to capture *conceptual understanding* rather than surface-level correctness.

## Validation
To validate applicability, I will measure whether the generated prompts:  
1. Accurately identify misunderstandings (e.g., wrong loop constructs, scope issues).  
2. Encourage reflection instead of providing direct solutions.  
3. Maintain clarity and accessibility for students at different skill levels.  

Models will be judged on criteria including **accuracy**, **interpretability**, **educational usefulness**, and **computational cost**. Among open models, **CodeT5** appears promising due to its training on large code corpora, making it capable of highlighting patterns in student code. However, limitations exist in domain-specific educational insights (e.g., aligning feedback with pedagogy). Therefore, additional fine-tuning with educational datasets may be needed.
