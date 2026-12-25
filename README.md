# Week 02 — Clean Conversation Text and Redact Personal Identifiers

## Overview
This task focuses on preparing customer support conversations for machine learning by handling personal identifiers, cleaning conversation text, preserving important linguistic information, and ensuring proper dataset separation.

## Objectives
- Redact and verify personal identifiers.
- Normalize conversation text and turns.
- Preserve negation and speaker-role information.
- Prepare privacy-processed conversation data.
- Create training, validation, and testing datasets.
- Verify privacy masking and dataset split isolation.

## Project Structure

```text
Week-02/
│
├── dataset/
│   ├── anonymized_support_tickets.csv
│   └── polaris_support_tickets.csv
│
├── output/
│   ├── privacy_processed_tickets.csv
│   ├── train_tickets.csv
│   ├── validation_tickets.csv
│   └── test_tickets.csv
│
├── src/
│   └── week02.ipynb
│
└── README.md
```

## Implementation and Verification

### 1. Privacy and Identifier Handling
- Inspected original and anonymized support ticket data.
- Examined existing masking of email addresses and customer names.
- Compared original and anonymized ticket messages to verify identifier replacement.
- Checked subject and message body fields for remaining email addresses.
- Searched original message bodies for potential phone numbers using a selected pattern.
- Reviewed privacy-related fields to assess the effectiveness of existing anonymization.

### 2. Conversation Text Cleaning
- Normalized conversation text by removing unnecessary whitespace and line breaks.
- Prepared consistent text for downstream processing.
- Checked that meaningful conversation content was retained during normalization.

### 3. Linguistic Information Preservation
- Verified that negation words and expressions were preserved.
- Retained speaker-role information to maintain the distinction between conversation participants.
- Checked that text cleaning did not remove important conversational meaning.

### 4. Dataset Preparation and Splitting
- Prepared the privacy-processed support ticket dataset.
- Split the dataset into training, validation, and testing sets.
- Used ticket IDs to maintain separation between the datasets.
- Checked for overlapping ticket IDs across all three splits.
- Verified the record counts and consistency of the final datasets.

## Verification Results

- Existing email anonymization markers and customer-name placeholders were identified.
- No remaining email matches were detected in the checked anonymized subject and body fields.
- No potential Indian mobile numbers were detected in the original body using the selected phone-number pattern.
- Text normalization was checked.
- Negation and speaker-role preservation were verified.
- Ticket ID overlap across training, validation, and testing datasets was checked.

## Dataset Splitting

| Dataset | Records |
|---|---:|
| Training | 15,356 |
| Validation | 3,839 |
| Testing | 4,799 |
| **Total** | **23,994** |

## Key Outputs

- `privacy_processed_tickets.csv` – Privacy-checked and normalized support ticket data.
- `train_tickets.csv` – Training dataset.
- `validation_tickets.csv` – Validation dataset.
- `test_tickets.csv` – Testing dataset.

## Tools and Technologies
- Python
- Pandas
- Regular Expressions
- Jupyter Notebook
- CSV
