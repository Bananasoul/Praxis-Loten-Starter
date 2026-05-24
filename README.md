# Simulateur Kiné Starter — Praxis Loten

Outil pédagogique bilingue FR/DE pour kiné fraîchement diplômé·e ou en réorientation envisageant un démarrage en **indépendant principal** (avec ou sans activité salariée parallèle en hôpital ou maison de repos).

## Pourquoi cet outil

Démarrer en kiné indépendant·e en Belgique est une vraie décision financière. Cet outil :
- Calcule en temps réel ton **net mensuel moyen 1ère année** avec mode **ramp-up progressif** (mois 1 → mois 12)
- Intègre le dispositif **primo-starter INASTI 2026** (économie ≈ 1 760 € la 1ère année)
- Applique les **tranches IPP** qui repartent de zéro pour un indépendant pur
- Calcule ton **matelas de sécurité** recommandé (6 ou 9 mois de charges)
- Explique chaque concept financier avec des **métaphores accessibles** (escalier, parachute, tirelire, petites roues du vélo)

## Public cible

- Kinésithérapeute fraîchement diplômé·e (post-master)
- Reconversion / changement de statut vers l'indépendance
- Toute personne envisageant un démarrage en indépendant principal (avec option salariat partiel parallèle)

## Caractéristiques techniques

- **Stack** : HTML/CSS/JS vanilla, aucune dépendance backend
- **Bilingue** : Français / Allemand (toggle FR/DE)
- **Responsive** : mobile / tablette / desktop
- **Calculs intégrés** : INASTI 2026, primo-starter, IPP 2026, communale Eupen 7%, PLCI, mutuelle indépendant, assurance incapacité
- **Hébergement** : Vercel (fichiers statiques)

## Architecture du simulateur

8 cards thématiques :
1. **Ton profil** — situation familiale, enfants
2. **Activité salariée parallèle** (optionnelle, défaut 0 = indépendant pur)
3. **Volume cabinet en mode ramp-up** — slider mois 1 + slider mois 12 + calcul moyenne automatique
4. **Tarification & nomenclature INAMI** — conventionnement, tarifs M24/F/Fb/F/M48
5. **Rétrocession au cabinet** — modèle Praxis Loten 20%/700€ plafonné
6. **Charges déductibles** — matériel, RC, mutuelle, assurance incapacité, comptable, PLCI…
7. **Comprendre comment ça marche — l'indépendant principal pour les nuls**
   - 7.1 Sécurité sociale et fiscalité (métaphore du gâteau)
   - 7.2 Primo-starter (petites roues du vélo)
   - 7.3 IPP escalier
   - 7.4 Calendrier des paiements + piège N+2
   - 7.5 PLCI tirelire à 2 portes
   - 7.6 Couverture sociale — filet de sécurité
8. **Matelas de sécurité** — calcul automatique du capital à provisionner avant démarrage

## Données réglementaires intégrées (sources)

- **INASTI 2026** : cotisations principal 917,58 €/trim, primo-starter 478,44 €/trim, seuil revenu 8 972,07 € — sources Acerta, UCM, INASTI
- **IPP 2026** : tranches 25/40/45/50 %, quotité exemptée ~10 570 €
- **Communale Eupen** : 7 %
- **Convention M/25** : indexation +2,72 %, règle des -25 % pour déconventionnés
- **PLCI** : 3,17 % du revenu net (max ~3 600 €/an)

## Disclaimer

Cet outil fournit des **estimations indicatives** à des fins pédagogiques. Les chiffres dépendent de chaque situation personnelle et les barèmes évoluent chaque année. **Avant toute décision engageante, valide ton plan avec un·e comptable.**

## Crédits

Outil interne Praxis Loten · Eupen, Belgique · Mise à jour : mai 2026
