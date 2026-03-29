# LinguoCheck
This project is a Multilingual Spell and Grammar Correction System built entirely in Python. It uses a hybrid architecture that combines traditional algorithmic logic with modern Deep Learning to refine text.
This project implements a Multilingual Spell and Grammar Correction System that leverages a hybrid approach of traditional algorithms and modern Deep Learning. By utilizing langdetect for automatic language identification and pyspellchecker for dictionary-based corrections, the system can handle eight different languages. For English specifically, it integrates a T5 Transformer model via the Hugging Face library to perform context-aware grammatical refinement, fixing complex issues like subject-verb agreement and tense. The architecture is designed to be running entirely on a Python stack with optional GPU acceleration through PyTorch for high-performance text processing.
​Key Technical Highlights
​Hybrid Pipeline: Combines fast, rule-based spell checking with heavy-duty neural grammar correction.
​Context Awareness: Unlike simple autocorrect, the T5 model understands how words relate to each other in a sentence.
​Dynamic Adaptation: Automatically swaps linguistic dictionaries based on the detected input language.
​Hardware Optimized: Detects and utilizes NVIDIA GPUs (via CUDA) to speed up the AI inference process.
