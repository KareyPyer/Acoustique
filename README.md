# Simulation et analyse spectrale d'une cloche en bronze

Portage Jupyter (corrigé et amélioré) d'un modèle physique simplifié de cloche en bronze,
originellement écrit en Maxima (`cloche_mac.txt`) et Python (`spectre.py`).

Le dépôt contient deux notebooks qui s'enchaînent :

1. **`cloche_bell_simulation.ipynb`** — dérive une fréquence fondamentale à partir d'un
   bilan d'énergie simplifié, génère le signal temporel de la cloche (deux modes : harmonique
   pur et « quasi-cloche »), l'exporte en `.txt`/`.wav`.
2. **`spectre_bell_analysis.ipynb`** — charge les fichiers `.txt` produits par le premier
   notebook et en trace la forme d'onde et le spectrogramme (STFT), avec suivi du partiel
   dominant et comparaison entre modes.

## Arborescence

```
.
├── README.md
├── cloche_bell_simulation.ipynb
├── spectre_bell_analysis.ipynb
├── cloche_mac.txt              # script Maxima original (référence)
├── spectre.py                  # script Python original (référence)
└── (générés à l'exécution)
    ├── signal_cloche_harmonique.txt
    ├── signal_cloche_quasi_cloche.txt
    ├── cloche_harmonique.wav
    ├── cloche_quasi_cloche.wav
    └── spectrogramme_*.png
```

## Prérequis

- Python ≥ 3.10
- Jupyter (`jupyter`, `notebook` ou JupyterLab)
- `numpy`, `sympy`, `scipy`, `matplotlib`

Installation rapide :

```bash
pip install jupyter numpy sympy scipy matplotlib
```

## Utilisation

Exécuter les notebooks **dans l'ordre**, cellule par cellule (`Run All` fonctionne aussi) :

```bash
jupyter notebook cloche_bell_simulation.ipynb
jupyter notebook spectre_bell_analysis.ipynb
```

Le second notebook a besoin des fichiers `.txt` générés par le premier (variable
`chemin_signal` en tête de notebook, à adapter si les fichiers sont renommés ou déplacés).

## Modèle physique et limites

Le modèle repose sur un bilan d'énergie 1D très simplifié (pas une théorie de coque mince
à la Rayleigh, ni une résolution par éléments finis) :

- La fréquence fondamentale est dérivée symboliquement (sympy) à partir de la densité, de
  la vitesse du son dans le bronze et de la géométrie de la cloche (rayon, longueur).
- Le mode **« quasi-cloche »** utilise des ratios de partiels empiriques (hum, prime, tierce,
  quint, nominale...) inspirés des cloches réelles, pour reproduire leur timbre inharmonique
  caractéristique — ces ratios ne sont pas recalculés à partir de la géométrie, c'est une
  approximation assumée.
- Pour une simulation physiquement rigoureuse, une décomposition modale sur la géométrie
  réelle de la cloche (éléments finis de coque mince) serait nécessaire.

## Principales corrections et améliorations par rapport aux scripts originaux

**`cloche_mac.txt` → `cloche_bell_simulation.ipynb`**
- Sélection explicite et vérifiée de la racine positive de ω (l'original supposait à tort
  que `sol[1]` était toujours la racine positive).
- Calcul vectorisé (numpy) au lieu d'une boucle point par point.
- Ajout du mode « quasi-cloche » (partiels inharmoniques) et d'un amortissement dépendant
  de l'ordre du partiel.
- Export audio `.wav` en plus du `.txt`, avec écoute directe dans le notebook.

**`spectre.py` → `spectre_bell_analysis.ipynb`**
- Gestion d'erreur si le fichier `.txt` est absent ou l'échantillonnage non uniforme
  (l'original échouait silencieusement ou avec une trace peu claire).
- Résolution temps/fréquence resserrée et documentée (≈78 tranches temporelles contre ≈7
  dans l'original, sur le même signal de 0,1 s).
- Échelle dB optionnelle, suivi du partiel dominant, comparaison automatique entre
  plusieurs fichiers de signal, export `.png` des figures.

## Auteur

Pyer Karey
