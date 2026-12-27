# Dziennik decyzji

| # | Data | Decyzja | Alternatywy | Uzasadnienie | Eksperyment |
|---|---|---|---|---|---|
| 1 | 12.12.2026 | Zbiór AID | WEAPD | Gotowe foldery per klasa; WEAPD niepewna dostępność | – |
| 2 | 12.12.2026 | ResNet18 | MobileNetV3, EfficientNet-B0 | Szybki trening, dobrze znosi INT8 | – |
| 3 | 12.12.2026 | Podział 50/10/40 | 70/15/15 | Brak oficjalnego podziału; 50% train jak w literaturze, da się porównać wynik | – |
| 4 | 27.12.2026 | Duplikaty po korelacji miniaturek 16×16 (próg 0,99), usuwane przed podziałem | MD5 plików | MD5 nie znalazł nic, a korelacja znalazła 2 pary, obie rozdzielone między części podziału (wyciek) | `eda.ipynb` |
