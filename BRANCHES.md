# Branches — Atelier structure

Mis à jour le 12/12/2026. Fichier fabriqué automatiquement.

## Comment on travaille

```
main ─────────●──────────────●────────  (ce qui peut partir en ligne)
               \            /
feature/<sujet> ●──●──●───●   (un sujet = une branche, fusion après accord de Luca)
fix/<nom>       petite correction, même règle
```

- Jamais de commit direct sur `main`.
- Une branche est fusionnée dans `main` seulement quand Luca l'a validée.
- « (en cours) » dans un message de commit = sauvegarde pas encore validée.

## Récupérer tout l'arbre sur un autre PC

```
git clone <adresse du dépôt>      # première fois
git fetch --all --prune           # ensuite : récupère toutes les branches
git log --graph --oneline --all   # voir l'arbre des modifications
git switch feature/<sujet>        # aller sur une branche
```

## Les branches

| Branche | Dernier changement | Date | Dans main ? |
|---|---|---|---|
| `main` | Bouton Cours : lien vers le cours de structures | 02/12/2026 | — |
| `feature/vues-jonctions` | Coupe et plan en deux vues liées, jonctions des barres refaites | 26/11/2026 | oui |
| `feature/plan` | Ajout des feuilles Plan : murs, cloisons, poteaux, portes, fenêtres, trames, escaliers et | 23/11/2026 | oui |
