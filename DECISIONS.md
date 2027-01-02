# Dziennik decyzji

| # | Data | Decyzja | Alternatywy | Uzasadnienie | Eksperyment |
|---|---|---|---|---|---|
| 1 | 12.12.2026 | Zbiór AID | WEAPD | Gotowe foldery per klasa; WEAPD niepewna dostępność | – |
| 2 | 12.12.2026 | ResNet18 | MobileNetV3, EfficientNet-B0 | Szybki trening, dobrze znosi INT8 | – |
| 3 | 12.12.2026 | Podział 50/10/40 | 70/15/15 | Brak oficjalnego podziału; 50% train jak w literaturze, da się porównać wynik | – |
| 4 | 27.12.2026 | Duplikaty po korelacji miniaturek 16×16 (próg 0,99), usuwane przed podziałem | MD5 plików | MD5 nie znalazł nic, a korelacja znalazła 2 pary, obie rozdzielone między części podziału (wyciek) | `eda.ipynb` |
| 5 | 02.01.2027 | Dwie strategie: A – zamrożony backbone, lr 1e-3; B – fine-tuning całości, lr 1e-4; obie Adam, 10 epok; wybór po macro-F1 na val | Fine-tuning tylko ostatnich bloków, strojenie wielu lr | Wymagane porównanie; mniejszy lr w B chroni wagi z ImageNet; bez strojenia wielu wariantów, żeby zachować prostotę | `train.ipynb`, `experiments.csv` |
| 6 | 02.01.2027 | Próg `unknown` = 5. percentyl pewności poprawnych odpowiedzi na val | Stały próg 0,5 | Próg wynika z danych, a koszt jest znany: tracimy ok. 5% poprawnych odpowiedzi | `train.ipynb`, sekcja 7 |
| 7 | 02.01.2027 | Model końcowy: strategia B (fine-tuning całości) | Strategia A (zamrożony backbone) | Macro-F1 na val: B 95,3%, A 87,0%; koszt to ok. 2 razy dłuższy trening (48 i 22 min na CPU) | `experiments.csv` |
