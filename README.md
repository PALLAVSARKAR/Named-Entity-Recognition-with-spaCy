# Clinical Named Entity Recognition with spaCy

This project focuses on training a **custom Named Entity Recognition (NER)** model using [spaCy](https://spacy.io/) to extract medical entities from clinical text.

## Objective

Identify entities like:
- **Medical Conditions** (e.g., diarrhea, dehydration)
- **Medicines** (e.g., Loperamide, Pepto-Bismol)
- **Pathogens** (e.g., Hantavirus)

## Dataset

Custom-annotated clinical sentences using the following entity labels:
- `MEDICALCONDITION`
- `MEDICINE`
- `PATHOGEN`

## Tools & Libraries

- `spaCy 3.7`
- `Python`
- `Google Colab`
- `DocBin` for binary storage
- `displaCy` for visualization

## Training Steps

1. Parsed annotations into spaCy format
2. Checked span alignment to avoid skipped entities
3. Trained a blank English model using `spacy.blank("en")`
4. Saved and tested on custom input

## Output Example

> _"The patient diagnosed with **diarrhea** and **dehydration** was treated with **Loperamide** and **Pepto-Bismol**, after testing positive for the **Hantavirus** pathogen."_

NER tags:  
- `diarrhea` → MEDICALCONDITION  
- `Loperamide` → MEDICINE  
- `Hantavirus` → PATHOGEN

