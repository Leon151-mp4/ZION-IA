# ZION-IA

Experimental Python terminal assistant that uses machine learning (`scikit-learn`) to classify user text and route commands. Built for learning, experimentation, and modular extension.

## Features

- Interactive command-line interface (CLI)
- Intent and text classification with `scikit-learn` and `NumPy`
- Local training dataset inside `data/`
- Modular layout separating model logic (`brain/`) and actions (`commands/`)
- Persistent user data storage *(planned)*

## Project Structure

```text
ZION-IA/
├── brain/      # Text classification and model logic
├── commands/   # Command handlers triggered by predictions
├── data/       # Training dataset
├── main.py     # CLI entry point
├── LICENSE     # MIT License
└── README.md
```

## Requirements

- Python 3.15+ *(adjust to the lowest version you have tested)*
- `numpy`
- `scikit-learn`

## Getting Started

```bash
git clone https://github.com
cd ZION-IA
python -m venv .venv
source .venv/bin/activate
pip install numpy scikit-learn
python main.py
```

## Example Usage

```text
> hello
[ZION] Greeting detected -> running greeting command
```

*(Replace the sample prompt and output above with a real run from your terminal.)*

## Status

Under active development.

## License

Released under the [MIT License](LICENSE).
