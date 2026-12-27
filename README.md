# Alimentation stabilisée 12V (LM7812)

Alimentation linéaire 12V réalisée avec KiCad et gravée sur PCB maison, alimentée par un transformateur abaisseur et un pont de diodes discret.

## Caractéristiques
- **Régulation** : LM7812 (TO-220)
- **Redressement** : Pont de diodes 4x 1N4007
- **Filtrage / découplage** : 1000 µF (entrée) + 100 nF (sortie)
- **Visualisation** : LED + résistance de limitation 220 Ω
- **Connectique** : Borniers d'entrée (`J1`) et de sortie (`J2`)

## Nomenclature (BOM)
| Référence | Composant | Quantité |
|---|---|---|
| U1 | LM7812 (TO-220) | 1 |
| D1–D4 | Diode 1N4007 | 4 |
| C1 | Condensateur électrolytique 1000 µF | 1 |
| C2 | Condensateur céramique 100 nF | 1 |
| R1 | Résistance 220 Ω | 1 |
| D5 | LED | 1 |
| J1, J2 | Bornier à vis 2 broches | 2 |

## Notes
- Prévoir un dissipateur thermique sur le LM7812 selon la charge.
