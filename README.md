# aid-scene-classification

Klasyfikacja scen lotniczych (AID, 30 klas) – transfer learning ResNet18 → ONNX → INT8 → FastAPI w Dockerze.

## Zbiór danych
**AID – Aerial Image Dataset** (kategoria A8): 10 000 obrazów 600×600, 30 klas, ~2,6 GB.
- Strona: https://captain-whu.github.io/AID
- Mirror: https://huggingface.co/datasets/blanchon/AID
- Licencja: użycie wyłącznie edukacyjne.
- Cytowanie: Xia G.-S. i in., *AID: A Benchmark Dataset for Performance Evaluation of Aerial Scene Classification*, IEEE TGRS 55(7), 2017.

## Uruchomienie
_W przygotowaniu_

## Status
- [x] Deklaracja zbioru i repozytorium
- [ ] Checkpoint 1 (07.01): trening PyTorch, metryki, raport
- [ ] Checkpoint 2 (14.01): ONNX, test zgodności, INT8, benchmark
- [ ] API + Docker + testy (21.01)
