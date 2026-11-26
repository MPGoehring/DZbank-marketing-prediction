# Bank Marketing Prediction

Take-Home Assignment zur Vorhersage von Festgeldabschlüssen auf Basis des UCI Bank Marketing Datensatzes.

## Projektinhalt

Die Analyse umfasst:

- Datenverständnis und Datensatzvergleich
- Explorative Datenanalyse (EDA)
- Datenvorverarbeitung
- Logistische Regression als Baseline-Modell
- Random Forest als Vergleichsmodell
- Feature-Importance-Analyse
- Management Summary
- Weiterführende Fragestellungen

## Verwendete Technologien

- Python 3.14.7 (virtuelle Umgebung)
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Seaborn
- ucimlrepo

## Projektstruktur

```text
.
├── data/
├── plots/
├── 01_data_review.ipynb
├── README.md
└── requirements.txt
```

## Installation

Virtuelle Umgebung erstellen:

```bash
python -m venv .venv
```

Aktivieren:

Linux / macOS

```bash
source .venv/bin/activate
```

Windows

```bash
.venv\Scripts\activate
```

Pakete installieren:

```bash
pip install -r requirements.txt
```

alternativ:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn ucimlrepo
```

## Ergebnis

Der Random Forest erzielt bessere Recall- und F1-Score-Werte als die logistische Regression und eignet sich daher besser zur Identifikation potenzieller Festgeldabschlüsse.
