# Non-Target-Analysis-Toolbox
Boîte à outils pour l'analyse non ciblée de composés en UHPLC-HRMS (mode ESI)
=====================================================================================
Fichier du programme : NTA-Toolbox_1.0.py (décembre 2026)
Autrice : Esther Deshayes (Master Gestion de l'Environnement, parcours Métrologie pour les Environnements
Vulnérables ou Anthropisés, Aix-Marseille Université), sous la supervision d'Adrien Tanti, doctorant.

Une seule fenêtre, en français, pour traiter des résultats non ciblés : lire les classeurs exportés
(Compound Discoverer ou remplis à la main), identifier les composés (PubChem, DrugBank, TrAMS, score
d'identification et niveaux de Schymanski), trouver leur origine probable, évaluer leur toxicité,
faire les tests statistiques et les graphiques, puis enregistrer un rapport Excel.
Les fichiers d'origine ne sont jamais modifiés. Aucune intelligence artificielle n'est utilisée ;
internet ne sert qu'à interroger des bases publiques (PubChem, NORMAN, OPSIN, TrAMS), sans compte ni clé.


1. INSTALLATION 
--------------------------------
1. Installer Python 3.10 ou plus récent : https://www.python.org/downloads/
   Windows : cocher « Add python.exe to PATH ». Linux : sudo apt install python3-tk
2. Récupérer l'interface : https://github.com/[identifiant]/NTA-Toolbox
   - sans Git : bouton « Code » > « Download ZIP », puis décompresser dans un dossier de travail ;
   - avec Git : git clone https://github.com/[identifiant]/NTA-Toolbox.git (mise à jour : git pull).
3. Dans un terminal ouvert dans ce dossier (Windows : touche Windows, « cmd », Entrée) :
       python -m pip install -r requirements.txt
   ou : python -m pip install pandas numpy scipy matplotlib openpyxl requests pillow
   Facultatif (familles chimiques d'après la structure) : python -m pip install rdkit
   macOS et Linux : écrire « python3 » à la place de « python ».
4. Lancer : python NTA-Toolbox_1.0.py (ou double-clic, ou exécution dans Spyder).
   Au premier lancement, le dossier Documents\Analyse_non_ciblee_bases est créé (partie 6).


2. DÉMARRAGE 
-------------------
Rien n'est obligatoire : on prend seulement les outils dont on a besoin.
1. Outils > « Importer des classeurs... ». L'Environnement (à gauche) montre chaque feuille :
   ✓ données lues, ℹ feuille d'information (liste, étalons...), ✗ refusée. Le Journal résume l'import.
2. Si besoin, Données > Feuilles : cliquer une feuille dans l'Environnement, puis clic droit sur une
   information (choisir ou renommer la colonne) ou sur une variable (type, groupe, renommer).
3. Identification : étapes 1 à 5 (partie 4).
4. Comparer et analyser : cocher un test, compléter la phrase à trous, puis « ▶ LANCER L'ANALYSE ».
5. Résultats : regarder, modifier les graphiques, puis Session > « Enregistrer les résultats... ».
Chaque fois qu'un fichier est écrit, le programme demande son nom et son dossier.
Pour reprendre un travail : Session > « Reprendre la dernière session ».


3. LA FENÊTRE
-------------
Menus
  Session ....... reprendre, ouvrir, enregistrer la session ; ouvrir, enregistrer les résultats ; exporter une
                  feuille du rapport (CSV, XLSX ou TXT) ; effacer tous les résultats ; quitter.
  Outils ........ importer des classeurs ou une bibliothèque ; relire les classeurs ; répartir un export.
  Paramètres .... tous les réglages (tolérances, seuils, graphiques, PCoA et CAH, score d'identification).
  Information ... télécharger ce README ; citation et références.
Onglets
  Données ................ Feuilles (colonnes reconnues, types et groupes des variables) ; Bibliothèques.
  Comparer et analyser ... analyses (toxicité) et tests statistiques.
  Identification ......... les 5 étapes de l'identification.
  Résultats .............. graphiques par thème, tableau des tests, éditeur de graphiques.
Types de variables : Mesure, Entrée, Traitée, Rejet, Système, Blanc protocole, Blanc analytique, Blanc,
Ignorer (devinés d'après le nom, modifiables par clic droit). Renommer ne change que le nom affiché.


4. IDENTIFICATION
-----------------
1. Informations ........ SMILES, CAS, formule, masse, logKow, pKa, PNEC... depuis PubChem et / ou DrugBank,
                         écrits dans une copie du classeur ; prépare les fichiers pour TrAMS (ESI+ et ESI-).
2. RTI (TrAMS) ......... importer le ou les batch_results.csv de la plateforme http://rti.chem.uoa.gr
3. Score d'identification : score d'Alygizakis et al. (2023), puis niveau de Schymanski (1 à 5).
                         Critère de rétention : RTI mesuré à ± 20 % du RTI prédit.
4. Origine ............. origine probable de chaque composé des mesures, première règle vérifiée :
                         blanc (aire < 3 x celle du blanc), dans la liste de référence du groupe, métabolite
                         d'un composé de la liste, filière (entrée, traitée ou rejet), système, métabolisme
                         endogène, médicament hors liste, matériaux du dispositif, alimentation /
                         environnement, indéterminée.
5. Bibliothèques ....... recherche de chaque pic dans vos bibliothèques personnelles (masse, tR, MS2),
                         avec un niveau de Schymanski pour chaque correspondance.
Une ligne du classeur = un composé : les lignes ne sont jamais réunies, ESI+ et ESI- restent séparés.


5. TESTS ET RÉSULTATS
---------------------
Phrase à trous : « Comparer [donnée] entre [facteur] », « Relier [X] et [Y] »... « ＋ » ajoute un terme.
Ligne de comptage : effectif de chaque groupe ; décocher un groupe l'exclut du test.
Les résultats de chaque lancement s'ajoutent aux précédents (clic droit > Retirer).
  Comparer des groupes .. normalité (Shapiro-Wilk) et variances (Levene), puis t de Student ou de Welch,
                          Mann-Whitney, ANOVA + Tukey, ANOVA de Welch + Games-Howell, Kruskal-Wallis + Mann-Whitney
                          (BH) ; tailles d'effet avec IC 95 %. « ＋ » 2e facteur : ANOVA à deux facteurs ou
                          Scheirer-Ray-Hare ; « ＋ » covariable : ANCOVA ou ANCOVA sur les rangs.
  Apparié ............... t apparié, Wilcoxon signé, Friedman (case « apparié »).
  Relier ................ corrélation de Pearson ou Spearman (BH pour plusieurs paires) ; régression simple ou multiple.
  Effectifs ............. Chi-2, Fisher exact ou Chi-2 Monte-Carlo.
  Composition ........... Comparaison de présence (Venn, UpSet, listes de référence), Jaccard, PCoA, CAH (Ward),
                          PERMANOVA, Mantel, Wilcoxon.
Seuil : p < 0,05. Toxicité : quotient de risque RQ = concentration / PNEC, dépassements de PNEC.
Rapport Excel : une feuille par résultat, feuille « Explication_des_tests » ; graphiques en PNG, JPG ou PDF,
modifiables avant export (textes, couleurs, légende, axes, taille).


6. LE DOSSIER DES BASES : Documents\Analyse_non_ciblee_bases
-------------------------------------------------------------
Le même pour toutes les versions : caches PubChem / NORMAN / DrugBank (fonctionnement hors ligne ensuite),
base DrugBank (drugbank*.db, .xml, .zip ou vocabulary .csv), base NORMAN hors ligne, fichiers TrAMS,
bibliothèques personnelles (sous-dossier bibliotheques), dernière session.


7. EN CAS DE PROBLÈME
---------------------
- Feuille marquée ✗ : la raison est dans Données > Feuilles ; clic droit sur « Composé » > Choisir la colonne.
- « PubChem inaccessible » : pas d'internet ou pare-feu ; tout le reste fonctionne.
- Un classeur ouvert dans Excel peut empêcher l'écriture d'une copie : le fermer.
- Analyse lente : Paramètres > Graphiques > 150 ppp pendant les essais.
- Toute erreur est écrite dans le Journal avec la ligne du programme concernée 

8. CITATION
-----------
Deshayes, E. (2026). NTA-Toolbox (Non-Target Analysis Toolbox), version 1.0 : interface d'analyse de données
non ciblée UHPLC-HRMS en mode ESI. Master Gestion de l'Environnement, Aix-Marseille Université.
Interface développée sous la supervision d'Adrien Tanti, doctorant, dans le cadre de son travail de thèse.

Principales références (liste complète avec les liens : Information > Citation)
- Démarche inspirée de Meyer C. et al. (2024), Environ. Sci. Technol. https://doi.org/10.1021/acs.est.4c00968
  (code : https://gitlab.com/Corina_Meyer/confidence-score-suspect-identification-with-lc-msms)
- Schymanski E.L. et al. (2014), Environ. Sci. Technol. 48:2097. https://doi.org/10.1021/es5002105
- Alygizakis N. et al. (2023), TrAC 159:116944. https://doi.org/10.1016/j.trac.2023.116944
- Aalizadeh R. et al. (2021), Anal. Chem. 93:11601. https://doi.org/10.1021/acs.analchem.1c02348 (TrAMS)
- PubChem : Kim S. et al. (2025), Nucleic Acids Res. 53:D1516. https://doi.org/10.1093/nar/gkae1059
- DrugBank : Knox C. et al. (2024), Nucleic Acids Res. 52:D1265. https://doi.org/10.1093/nar/gkad976
- NORMAN : https://www.norman-network.com/nds/ecotox/ ; https://www.norman-network.com/nds/susdat/
- Gower J.C. (1966), Biometrika 53:325 (PCoA) ; Anderson M.J. (2001), Austral Ecol. 26:32 (PERMANOVA) ;
  Benjamini Y., Hochberg Y. (1995), JRSS B 57:289 (BH).
- Python, NumPy, pandas, SciPy, Matplotlib, openpyxl, Requests, Pillow, RDKit (facultatif).
Traitement amont : Thermo Fisher Scientific, Compound Discoverer.
