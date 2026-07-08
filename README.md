# Motor Digital Twin

Jumeau numérique d'un moteur électrique PMSM, combinant le simulateur
GEM (gym-electric-motor) et des données réelles de capteurs (LEA,
Université de Paderborn).

## Statut
🚧 Phase 1/16 — mise en place de l'architecture conceptuelle

## Structure du projet
- `docs/` — notes et documentation par phase
- `data/` — données brutes et prétraitées
- `src/simulator/` — wrapper autour de GEM
- `src/digital_twin/` — cœur du jumeau numérique
- `src/estimation/` — filtre de Kalman pour états cachés
- `src/fault_detection/` — détection d'anomalies
- `src/prediction/` — maintenance prédictive et ML
- `src/dashboard/` — interface Streamlit