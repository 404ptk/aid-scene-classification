# Użycie narzędzi AI

| Narzędzie | Część projektu | Zakres użycia |
|---|---|---|
| Claude Code | Wybór tematu i zbioru | Analiza wymagań, porównanie zbiorów, weryfikacja dostępności/rozmiaru/licencji AID |
| Claude Code | Środowisko, EDA i podział danych | Napisanie `eda.ipynb`, `.gitignore`, `requirements-dev.txt` |
| Claude Code | Trening i ocena modelu | Kod w `train.ipynb`, przeformatowanie zdań dotyczących błędów |

## Przykłady pomyłek AI
1. **Duplikaty (27.12.2026).** AI zaproponowało szukanie duplikatów po MD5, które nie wykryło żadnego. Kontrolne porównanie miniaturek (też wykonane przez AI) znalazło 2 pary, m.in. `industrial_203` i `industrial_205` o identycznych pikselach, ale innych plikach. Po pierwszym podziale obie pary były w różnych częściach. Metodę zmieniono, a podział wygenerowano ponownie.
