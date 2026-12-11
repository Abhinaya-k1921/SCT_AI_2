# SQLAI – SQL-to-Text Fine-Tuning

## Project Overview
SQLAI is a fine-tuned language model project that converts SQL queries into clear natural-language explanations.

This project uses Parameter-Efficient Fine-Tuning (PEFT) with QLoRA and Unsloth.

## Model Configuration
- Base Model: Qwen3-4B
- Fine-Tuning: QLoRA / LoRA
- Framework: Unsloth
- GPU: NVIDIA Tesla T4
- LoRA Rank: 16
- Training Steps: 100

## Dataset
- Dataset: Spider Text-to-SQL
- Total Training Examples: 7,000
- Training Split: 6,300
- Validation Split: 700

The original question-SQL pairs were reversed to train SQL-to-Text generation.

## Training Results
- Final Training Loss: 0.482975
- Trainable Parameters: 33,030,144
- Total Parameters: 4,055,498,240
- Trainable Percentage: 0.81%

## Example

**SQL Query**
```sql
SELECT name FROM head WHERE age > 56;
```

**Generated Explanation**

What are the names of the heads older than 56?

## Project Structure
```text
SCT_AI_2/
├── data/
├── notebooks/
├── src/
├── outputs/
├── reports/
├── README.md
├── requirements.txt
└── .gitignore
```

## Technologies
Python, PyTorch, Hugging Face Transformers, Unsloth, TRL, PEFT, QLoRA and Google Colab.

## Author
Abhinaya

## Internship
SkillCraft Technology – AI Engineering Internship
