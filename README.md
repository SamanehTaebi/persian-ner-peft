# PERSIAN-NER-PEFT

Fine-tuning a Persian NER (Named Entity Recognition) model using **PEFT/LoRA**. The model classifies tokens as named entities (1) or non-entities (0).

## Overview
- Pre-trained model: `HooshvareLab/bert-fa-base-uncased`  
- Dataset: Persian NER (binary labels)  
- Technique: Parameter-Efficient Fine-Tuning with LoRA  
- Task: Token Classification  

## Workflow
1. Prepare dataset and split into train/validation/test.  
2. Load model and tokenizer.  
3. Apply LoRA and fine-tune.  
4. Evaluate using precision, recall, and F1-score.  
5. Compare with baseline model.
