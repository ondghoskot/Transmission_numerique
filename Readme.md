# Projet transmission numérique
## Simulation d'une modulation FSK
### contexte generale:
Surveillance et contrôle des réseaux électriques par des systèmes SCADA pour détecter et localiser rapidement les pannes.

Problématique de Communication : Transmission fiable d'alertes critiques depuis des sites distants (capteurs, IEDs dans les postes) vers un centre de contrôle, via des canaux bruités (lignes électriques, radio).

Cœur Technologique : Le rôle essentiel des modems industriels qui réalisent la modulation/démodulation. Ils transforment les données numériques en signaux analogiques robustes.

Solutions Étudiées : Modulation S-FSK (pour CPL sur lignes) et 4-FSK (pour radio), choisies pour leur résistance au bruit dans les environnements électriques hostiles.

Méthodologie : Simulation de ces systèmes de modulation à l'aide d'outils comme MATLAB/Simulink et GNU Radio/ python pour analyser les performances (robustesse, taux d'erreur) dans des conditions réalistes avant un prototypage matériel.
