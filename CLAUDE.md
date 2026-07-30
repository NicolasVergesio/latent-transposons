# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project goal

Unsupervised autoencoder trained on raw DNA sequences of human transposable elements (TEs). Two research questions:

1. **Inter-family structure:** do Alu, LINE/L1, SVA, and DNA transposons separate in latent space without labels?
2. **Intra-Alu evolutionary clock (primary):** does the latent space order Alu copies by evolutionary age (AluJ → AluS → AluY, old → young)? Kimura divergence from consensus is the age proxy; subfamily labels are only used for post-hoc validation, never during training.

## Stack

- Python + PyTorch, developed in Jupyter notebooks.
- Input data: FASTA sequences with Dfam/RepeatMasker annotations; Kimura divergence pre-computed externally.

## Input representation

Start with **k-mer frequencies** (3- or 4-mers → fixed-length vector, no alignment needed). One-hot encoding aligned to Alu consensus is a secondary option to explore later.

## Architecture

Dense autoencoder (no CNNs): encoder (linear → activation → …) → low-dimensional latent vector → decoder (mirrored). Labels never enter training.

## Key constraints

- Labels (family, subfamily, Kimura divergence) are **validation-only** — never fed to the model.
- Prefer incremental, verifiable steps: build a toy tensor, check shapes, confirm outputs before moving on.
- Alu sequences are ~300 bp; working with a manageable subset is expected.
