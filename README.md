# polars-hygiene-pipeline

**This repository implements a modular data hygiene pipeline for tabular CSV-style datasets using Polars.**

The focus is on **schema normalization,missingness analysis, column standardization, and explicit data/rejection contracts** intended to support downstream statistical or analytical workflows.

This project is not a **statistical model** and **does not perform inference.** It provides structured, audtiable preprocessing intended to make later modeling steps safer and more explicit.
