my_pytorch_project/
├── .venv/                      # Your local virtual environment (ignored by Git)
├── data/                       # Local data storage (ignored by Git)
│   ├── raw/                    # Immutable raw data
│   └── processed/              # Extracted and transformed data
├── models/                     # Saved model checkpoints and weights
├── src/                        # Core application source code
│   ├── __init__.py
│   ├── config.py               # Loads .env variables and hyperparameters
│   ├── dataset.py              # PyTorch Dataset and DataLoader logic
│   ├── model.py                # PyTorch nn.Module architecture definitions
│   └── utils.py                # Helper functions (logging, metrics, plotting)
├── .env                        # Local secrets and paths (ignored by Git)
├── .gitignore                  # Git exclusion rules
├── requirements.txt            # Python package dependencies
├── train.py                    # Main script to trigger model training
└── evaluate.py                 # Script to run evaluation on test data
