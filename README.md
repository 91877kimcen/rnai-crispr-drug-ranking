# RNAi and CRISPR drug-sensitivity rankings

Reproducibility materials for *Small estimated gains from RNA interference in ranking sensitivity to five drugs targeting pan-essential genes* by Kim Wang. The analysis compares DEMETER2 RNAi and CERES knockout scores using PRISM and GDSC2 drug-response data.

[Download Supplementary File S1 (code.zip)](https://raw.githubusercontent.com/91877kimcen/rnai-crispr-drug-ranking/main/code.zip)

Extract `code.zip` and open the included `README.md` for the full instructions. From the extracted directory, run the following commands with Python 3.12 or newer.

```sh
python prepare_inputs.py --inputs inputs
python reproduce.py --inputs inputs --output results
```

The package includes the source manifest, input checksums, analysis scripts, HGNC annotation snapshot and reference results. The preparation script retrieves the original screening datasets from their providers.

**SHA-256 of `code.zip`**

```text
6eeb73ff5544eb9f54afecfa6793ac0326b7d67ef5a1a2b7433924b9faae2758
```
