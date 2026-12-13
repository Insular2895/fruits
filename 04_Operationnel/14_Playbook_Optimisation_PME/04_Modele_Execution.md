---
type: playbook
status: draft_to_validate
stage: later_stage
updated: 2026-12-13
jurisdiction: France
tags: [Fruits, acquisition, buy-and-build, PME, cash-flow, BFR]
---

# Modèle financier intégré et plan d'intégration post-acquisition

[Retour au playbook](00_Index.md) — hypothèses de travail, à adapter à la cible.

## 1. Modèle BFR et cash

BFR exploitation = stocks + créances clients + autres actifs d'exploitation − dettes fournisseurs − avances clients − autres passifs d'exploitation (périmètre cohérent ; éviter double comptage).
DSO = créances moyennes / ventes à crédit × 365 ; DPO = dettes fournisseurs moyennes / achats à crédit × 365 ; DIO = stocks moyens / coût des ventes × 365. Utiliser bases TTC cohérentes pour créances/dettes ou retraitement HT ; stock en coût, pas en prix de vente. CCC = DIO + DSO − DPO, indicateur simplifié qui ne capture pas tous les acomptes/passifs.

Exemple HT simplifié, régime stable : CA 1 200 000 €, achats et coût des ventes 780 000 €, DSO 60, DPO 30, DIO 20. BFR ≈ 175 890 €. Après DSO 30, DPO 50, DIO 15 : BFR ≈ 23 836 €, libération ponctuelle ≈ 152 055 € (arrondis). Aucun revenu de pénalité ni économie d'intérêt incluse. Si DSO effectif 10, DPO 50, DIO 15 : BFR ≈ −41 918 €. Ce n'est pas une cible obligatoire ; une cession avec recours peut rester dette/créance au bilan. Calculer BFR publié et BFR économique avant factor.

Exemple transaction : fournisseur 6 500 € HT J0 payable J60 ; vente livrée J5 à 10 500 € HT ; cession ferme hypothétique J7 coût 3 % sur base HT simplifiée : net 10 185 €, contribution 3 685 € avant autres coûts ; avance de cash de 53 jours sur paiement fournisseur. Ce n'est pas une preuve de BFR négatif à l'échelle de la filiale. Inclure TVA, paie, charges fixes, réserves, délais et volume réellement encaissé.

Cash-flow libre opérationnel simplifié = EBITDA − impôts cash − capex − variation du BFR − autres décaissements opérationnels pertinents ; ensuite retrancher service de dette (intérêts et principal) et frais non déjà comptés. ROIC = NOPAT / capital investi moyen, périmètre et goodwill cohérents. La baisse de BFR n'est pas EBITDA ; coûts factor récurrents à inclure dans cash et classer comptablement selon nature. Pas de double comptage des frais ou des effets de BFR.

## 2. Avant acquisition — diligence

- Collecter 24 mois de balance âgée, ventes et marges par client/canal/SKU, factures/avoirs/litiges, historiques défaut et recouvrement, stocks, achats, échéances, saisonnalité, contrats, CGV, assurance et financement existants.
- Rapprocher données avec comptabilité, banque, TVA et contrats ; vérifier cessions, nantissements, retenues, DSO avant financement, clauses change-of-control, dépendance clients/fournisseurs et dettes hors bilan.
- Estimer BFR normalisé et mécanisme de prix d'acquisition / ajustement de BFR ; isoler saisonnalité et créances douteuses. Pas de double comptage de cash libéré dans prix, dette nette et synergies.
- Base case autonome sans nouvelles stratégies non prouvées. Financer prix + frais + BFR de démarrage + capex + réserve ; aucune dette ne dépend du factor ou de synergies non contractées. Vérifier covenants, sûretés et capacités de remontée de dividendes.
- Chiffrer chaque fiche : coût de mise en place, gain annuel récurrent, cash ponctuel, risque, temps, responsable. Go/no-go après revue de direction et juridique.

## 3. Plan 100 jours (proposé)

| Période | Responsable type | Travail / preuve de sortie |
| --- | --- | --- |
| J0–30 | DAF + comptabilité | baseline fiable, trésorerie 13 semaines, balance âgée, vérification CGV, contrôle de facturation et recouvrement ; aucun changement massif de prix |
| J31–60 | Commerce + achats + DAF | pilotes tarifs et acomptes, négociations fournisseurs, offres factor/assurance écrites, test de marge et acceptation |
| J61–100 | Direction filiale + DAF | déploiement par segment après mesure, documentation contrats, tableau de bord, rapprochements, plan de secours |
| Trimestriel | Direction + holding | revue de contribution, liquidité, conformité, risque et stop/ajustement ; distributions seulement après obligations et réserves |

## 4. Stress tests et critères d'arrêt

Tester séparément puis ensemble : CA −20 %, baisse de conversion après hausse prix, perte d'un top client, DSO +30 jours, DPO −15 jours, hausse stock +15 jours, factor refusant 50 % des factures ou retirant sa ligne, coûts factor +2 points, retours/litiges, taux de dette en hausse. Tous sont scénarios, pas probabilités. Simuler cash hebdomadaire, financement de remplacement, dette et covenant ; stop ou réduire crédit si minimum de liquidité, contribution ou covenants ne tiennent pas. Seuils spécifiques à chaque entreprise et approuvés avant acquisition.

## 5. KPI mensuels (hebdomadaires pour liquidité)

CA externe net, marge contributive par canal/client, remise effective, EBITDA normalisé, cash-flow libre avant/après dette, BFR et BFR avant cession, DSO/DPO/DIO, CCC, encours et % échus, pertes sur créances, coût factor sur nominal et cash financé, taux d'acceptation, concentration top 5, prévision 13 semaines, service de dette et covenants, ROIC. Comparer au baseline et à un scénario sans action ; distinguer gains ponctuels et récurrents.

## 6. Sources, statut et limites

- [Service Public — délais de paiement B2B](https://entreprendre.service-public.gouv.fr/vosdroits/F23211) et [Légifrance L441-10](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000038414392), consultés le 13/12/2026.
- [Service Public — CGV](https://entreprendre.service-public.gouv.fr/vosdroits/F33527) : à revalider avec les textes et le secteur.
- [Bpifrance Création — affacturage](https://bpifrance-creation.fr/encyclopedie/financements/credits-a-court-terme/laffacturage-renforcer-tresorerie-lentreprise) et [premières mesures de reprise](https://bpifrance-creation.fr/encyclopedie/reprendre-entreprise-etapes/demarrer-sa-nouvelle-vie/premieres-mesures) : pistes documentaires, pages non ouvertes lors de cette vérification.
- Aucun secteur cible, données réelles, contrat factor ni devis n'a été validé. Les chiffres sont pédagogiques. Vérifier chaque traitement juridique, fiscal et comptable avant exécution. Pas de confusion avec revenus immobiliers, pas de cash pooling SPV.
