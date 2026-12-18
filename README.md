# Code to evaluate classifiers for event classification

## folders

### test_data
Contains adjudicated and non-adjudicated labels for the three documents used by GLOBALISE as test data for event classification

### results
Contains all scores for precision, recall and f1 metrics for different classifiers. These results can be obtained by running _get_tables.py_

### genllm
Contains code to use and evaluate gpt5.1

## models evaluated
All classifiers evaluated were uploaded to Huggingface:
- https://huggingface.co/collections/StellaVerkijk/robe-event-classifiers-for-globalise
- https://huggingface.co/collections/StellaVerkijk/event-classifiers-trained-on-synthetically-augmented-data

The code that was used to fine-tune these models is published here: https://github.com/globalise-huygens/nlp-event-finetuning-experts

## publication

This code is used in the paper "ROBE: Reversed-Order-Biased-Experts for Extracting Extreme Long-tail Events from Historical Texts" by Stella Verkijk and Piek Vossen (2026) available at https://ceur-ws.org/Vol-4340/paper21.pdf
