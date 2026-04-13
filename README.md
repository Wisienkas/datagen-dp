# dwc-star-gen

Generate a frictionless DwC star-schema datapackage with controlled foreign-key violations.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Running

```bash 
python gen_dwc_star.py --occurrences 1_000_000 --datasets 1_000 --taxa 5_000 --agents 500 --error-rate 0.01 --out ./dwc_star --workers 16 --chunk 1_00000
```
