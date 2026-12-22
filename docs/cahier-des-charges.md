# Cahier des charges : envforge

**Environnements Kubernetes éphémères à la demande**

## Identification du document

| Rubrique | Contenu |
| --- | --- |
| Référence | CDC-ENVFORGE |
| Version | 2.0 |
| Date | 22 décembre 2026 |
| Statut | À valider |
| Auteur et porteur | Vaneck Minla'a Dongmo Mintidem |
| Nature | Projet personnel, à visée professionnelle |
| Dépôt | [github.com/VaneckMinlaa/envforge](https://github.com/VaneckMinlaa/envforge) |
| Période visée | 18 janvier – 14 février 2027 |
| Charge estimée | 60 heures |
| Budget | 0 € |

### Historique des versions

| Version | Date | Modification |
| --- | --- | --- |
| 1.0 | 22 décembre 2026 | Première rédaction |
| 2.0 | 22 décembre 2026 | Version formelle : acteurs, architecture, contraintes, recette, exploitation et validation |

### Conventions

- **EF** : exigence fonctionnelle. **ENF** : exigence non fonctionnelle. **RC** : test de recette.
- **Obligatoire** : sans elle, le projet n'est pas accepté. **Souhaitable** : réalisée si le planning le permet.
- « Doit » exprime une obligation.

## 1. Présentation du projet

### 1.1 Contexte

Une équipe de développement teste souvent ses changements dans un environnement partagé. Les développeurs s'attendent alors les uns les autres. Donner un environnement permanent à chacun règle ce problème, mais mobilise des ressources peu utilisées.

L'éditeur Cast AI mesure [8 % d'utilisation moyenne du processeur](https://cast.ai/reports/kubernetes-optimization-report/) dans les clusters qu'il analyse. Il vend une solution d'optimisation : ce chiffre est donc un ordre de grandeur.

### 1.2 Problématique

Comment donner à chaque changement un environnement complet et isolé, sans intervention manuelle et sans laisser de ressources inutilisées ?

### 1.3 Objectifs

- **Objectif général :** créer un environnement par merge request et le supprimer quand il ne sert plus.
- **O1 :** rendre l'environnement disponible en moins de 5 minutes.
- **O2 :** faire fonctionner au moins trois environnements en même temps, sans interférence.
- **O3 :** ne laisser aucune ressource après suppression.

## 2. Périmètre

**Inclus :** plateforme créée par le code, cycle de vie des environnements, isolation, quotas, supervision et mesures.

**Exclu :** production, portail web, facturation par équipe, copie de données réelles et haute disponibilité.

**Application de démonstration :** podinfo, légère. Online Boutique pourra la remplacer si la mémoire le permet.

## 3. Acteurs

| Acteur | Rôle | Droits |
| --- | --- | --- |
| Développeur | Demande, utilise et ferme un environnement | Branches et merge requests du projet |
| Administrateur de la plateforme | Installe, met à jour et surveille | Terraform et administration du cluster |
| Pipeline | Teste, construit et publie l'image | Registre d'images, aucun accès au cluster |
| Argo CD | Crée, met à jour et supprime les environnements | Lecture de GitLab, écriture dans les namespaces d'environnement |

Le porteur du projet assure les deux rôles humains.

## 4. Cas d'utilisation

| N° | Cas | Déroulement attendu |
| --- | --- | --- |
| CU-01 | Demander un environnement | Le développeur ajoute le label `preview`, puis ouvre l'URL affichée |
| CU-02 | Tester un nouveau commit | L'environnement est mis à jour automatiquement |
| CU-03 | Terminer | La fusion ou la fermeture supprime l'environnement |
| CU-04 | Oublier un environnement | Il est supprimé après 48 heures sans commit |
| CU-05 | Reconstruire la plateforme | L'administrateur la recrée avec Terraform |
| CU-06 | Suivre l'usage | L'administrateur consulte le tableau de bord |

## 5. Exigences fonctionnelles

| N° | Exigence | Priorité | Critère d'acceptation |
| --- | --- | --- | --- |
| EF-01 | Le label `preview` doit créer un environnement | Obligatoire | Aucune autre action n'est nécessaire |
| EF-02 | Chaque environnement doit avoir une URL unique | Obligatoire | L'URL est affichée dans la merge request |
| EF-03 | Un nouveau commit doit mettre à jour l'environnement | Obligatoire | La version affichée correspond au commit |
| EF-04 | La fermeture doit supprimer l'environnement | Obligatoire | Aucun objet ni volume ne reste |
| EF-05 | L'inactivité doit supprimer l'environnement | Obligatoire | Suppression après 48 heures sans nouveau commit |
| EF-06 | Un environnement supprimé doit pouvoir être recréé | Obligatoire | Le label remis relance la création |
| EF-07 | L'administrateur doit suivre les environnements actifs et leur consommation | Souhaitable | Un tableau Grafana affiche ces données |

## 6. Exigences non fonctionnelles

| N° | Domaine | Exigence |
| --- | --- | --- |
| ENF-01 | Isolation | Un environnement ne peut pas contacter un autre environnement |
| ENF-02 | Ressources | Chaque environnement a un quota de CPU, de mémoire et de stockage |
| ENF-03 | Sécurité | Le pipeline n'a aucun accès au cluster |
| ENF-04 | Sécurité | Argo CD ne peut écrire que dans les namespaces d'environnement |
| ENF-05 | Sécurité | Aucun secret dans le dépôt ; les jetons ont une portée minimale et une date d'expiration |
| ENF-06 | Sécurité | Une merge request venant d'un dépôt externe ne crée jamais d'environnement |
| ENF-07 | Reproductibilité | Plateforme recréée de zéro avec Terraform, sans étape cachée |
| ENF-08 | Fiabilité | État Terraform distant et verrouillé |
| ENF-09 | Performance | Création et suppression en moins de 5 minutes chacune |
| ENF-10 | Qualité | Code Terraform contrôlé à chaque merge request (`fmt`, `validate`) |

## 7. Architecture

```mermaid
flowchart LR
    tf[Terraform] -->|installe| argo[Argo CD]
    mr[Merge request<br/>label preview] --> ci[GitLab CI]
    ci --> reg[(Registre)]
    argo -->|observe| mr
    argo --> e1[Environnement 12]
    argo --> e2[Environnement 15]
    reg --> e1
    reg --> e2
    e1 --> sup[Prometheus et Grafana]
    e2 --> sup
```

| Composant | Rôle | Raison du choix |
| --- | --- | --- |
| Terraform | Installer la plateforme | Reconstruction à l'identique |
| k3d avec Traefik | Fournir le cluster et les accès web | Léger, gratuit et reproductible |
| Argo CD ApplicationSet | Gérer les environnements | Sait observer les merge requests GitLab et leurs labels |
| GitLab CI | Tester et publier l'image | Outil fréquent dans les offres DevOps |
| Helm | Décrire l'application | Un seul modèle pour tous les environnements |
| Prometheus et Grafana | Mesurer l'usage | Outils courants de supervision |

Les versions sont figées au jalon J1 et inscrites dans le dépôt.

### Fonctionnement détaillé

- **URL :** le pipeline déclare un environnement GitLab. Son lien s'affiche dans la merge request, sans jeton supplémentaire.
- **Inactivité :** l'environnement GitLab expire 48 heures après le dernier déploiement. Son arrêt lance une tâche qui retire le label `preview`, et Argo CD supprime alors l'environnement.
- **Jeton de retrait du label :** jeton dédié, variable masquée, durée de 30 jours. Il n'est jamais disponible pour les dépôts externes.
- **Jeton d'Argo CD :** lecture seule, transmis à l'installation et absent de Git.
- **Nommage :** `mr-<numéro>` pour le namespace et l'adresse.

### Limites par environnement

| Ressource | Limite initiale |
| --- | --- |
| Processeur | 0,5 cœur |
| Mémoire | 512 Mo |
| Stockage | 1 Go |
| Nombre de pods | 5 |

Ces valeurs conviennent à podinfo et seront ajustées après les premières mesures.

## 8. Contraintes, hypothèses et prérequis

- **Contraintes :** aucun coût, un seul contributeur, environnements accessibles seulement en local.
- **Hypothèse 1 :** Argo CD, dans le cluster local, peut joindre GitLab par Internet.
- **Hypothèse 2 :** le PC reste allumé pendant les tests d'inactivité.
- **Données :** uniquement des données fictives.

| Prérequis | Minimum | Recommandé |
| --- | --- | --- |
| Mémoire du PC | 16 Go | 32 Go pour Online Boutique |
| Espace disque libre | 30 Go | 60 Go |
| Système | Linux, ou Windows avec WSL 2 | Fedora ou Ubuntu |
| Logiciels | Docker, k3d, kubectl, Helm, Terraform | Versions figées dans la documentation |
| Comptes | GitHub et GitLab | Identique |

## 9. Recette

| N° | Exigences | Test | Résultat attendu |
| --- | --- | --- | --- |
| RC-01 | EF-01, EF-02 | Ajouter le label à une merge request | Environnement accessible par l'URL affichée |
| RC-02 | EF-03 | Pousser un nouveau commit | Nouvelle version visible sans action manuelle |
| RC-03 | EF-04 | Fermer la merge request | Namespace, volumes et accès supprimés |
| RC-04 | EF-05 | Laisser expirer, avec un délai réduit à 10 minutes, puis à la valeur réelle | Suppression automatique dans les deux cas |
| RC-05 | EF-06 | Remettre le label | Environnement recréé |
| RC-06 | EF-07 | Ouvrir trois environnements et lire le tableau de bord | Trois environnements et leur consommation affichés |
| RC-07 | ENF-01 | Appeler un environnement depuis un autre | Connexion refusée |
| RC-08 | ENF-02 | Dépasser le quota de mémoire | Pod refusé, autres environnements intacts |
| RC-09 | ENF-03, ENF-04, ENF-05 | Contrôler les droits, les jetons et le dépôt | Aucun droit ni secret en trop |
| RC-10 | ENF-06 | Ouvrir une merge request depuis un dépôt externe | Aucun environnement créé |
| RC-11 | ENF-07, ENF-08 | Détruire puis recréer la plateforme ; lancer deux modifications en même temps | Plateforme fonctionnelle ; seconde modification bloquée |
| RC-12 | ENF-09 | Mesurer cinq créations et cinq suppressions | Médianes sous 5 minutes |
| RC-13 | ENF-10 | Proposer un code Terraform mal formé | Pipeline en échec |

## 10. Indicateurs

| Indicateur | Cible | Méthode de mesure |
| --- | --- | --- |
| Durée de création | Moins de 5 minutes | Du label à la première réponse correcte de l'URL |
| Durée de suppression | Moins de 5 minutes | De la fermeture à la disparition du namespace |
| Environnements simultanés | 3 au minimum | Résultat de RC-06 |
| Ressources oubliées | 0 | Inventaire automatique après suppression |
| Heures d'environnement évitées | À mesurer | Comparaison sur une semaine avec trois environnements permanents |

## 11. Livrables et planning

| Jalon | Livrables | Charge | Date visée |
| --- | --- | --- | --- |
| J1 | Plateforme créée par Terraform, versions figées | 15 h | 24 janvier 2027 |
| J2 | Environnement créé, mis à jour et supprimé avec une merge request | 18 h | 31 janvier 2027 |
| J3 | Isolation, quotas, droits et suppression après inactivité | 15 h | 7 février 2027 |
| J4 | Tableau de bord, recette, documentation et vidéo de moins de deux minutes | 12 h | 14 février 2027 |

## 12. Exploitation

| Opération | Procédure à fournir |
| --- | --- |
| Installer | Créer le cluster, puis appliquer Terraform |
| Mettre à jour | Modifier la version, relire le plan Terraform, appliquer, rejouer la recette |
| Renouveler les jetons | Remplacement avant expiration, sans modification du code |
| Débloquer un environnement | Diagnostic dans Argo CD, puis suppression forcée documentée |
| Arrêter et supprimer | `terraform destroy`, puis suppression du cluster |
| Surveiller | Environnements actifs, erreurs de synchronisation et mémoire du PC |

## 13. Risques

| Risque | Probabilité | Impact | Réponse |
| --- | --- | --- | --- |
| Mémoire insuffisante | Moyenne | Fort | Application légère, quotas, trois environnements au maximum |
| Lien affiché avant que l'application soit prête | Forte | Faible | Indiquer le délai et suivre l'état dans Argo CD |
| Suppression bloquée ou incomplète | Moyenne | Moyen | Inventaire automatique et procédure de déblocage |
| Fuite d'un jeton | Faible | Fort | Portée minimale, durée courte, variable masquée |
| Environnements non visibles en ligne par un recruteur | Certaine | Moyen | Vidéo de démonstration et installation reproductible |
| Retard dû aux examens ou au début du stage | Moyenne | Moyen | Reporter EF-07, seule exigence souhaitable |

## 14. Conditions de validation

Le projet est accepté si les trois conditions suivantes sont réunies :

1. Tous les tests liés à une exigence obligatoire sont réussis, avec leur preuve dans le dépôt.
2. Les indicateurs sont mesurés et publiés, même si une cible n'est pas atteinte. Tout écart est expliqué.
3. Une personne extérieure au projet peut l'installer en suivant uniquement la documentation.

Toute modification du périmètre ou d'une exigence obligatoire donne lieu à une nouvelle version de ce document.

| Rôle | Nom | Date | Décision |
| --- | --- | --- | --- |
| Porteur du projet | Vaneck Minla'a Dongmo Mintidem | À compléter | À compléter |
| Relecteur technique | À désigner | À compléter | À compléter |

## 15. Points ouverts

| N° | Question | Échéance |
| --- | --- | --- |
| 1 | Quelle licence pour le code ? | J1 |
| 2 | La mémoire du PC permet-elle d'utiliser Online Boutique ? | J1 |
| 3 | Qui fera la relecture technique ? | J3 |

## Annexe A. Glossaire

| Terme | Définition |
| --- | --- |
| Merge request | Demande de fusion d'une branche, dans GitLab |
| GitOps | Méthode où l'état voulu est décrit dans Git et appliqué automatiquement |
| IaC | Infrastructure décrite et créée par du code |
| Namespace | Espace logique qui sépare des ressources dans un cluster |
| Quota | Limite de ressources appliquée à un namespace |
| ApplicationSet | Ressource Argo CD qui crée et supprime des applications selon une source, ici les merge requests |
| Runner | Machine qui exécute les tâches d'un pipeline GitLab |

## Annexe B. Références

- [Cast AI : rapport 2026 sur l'optimisation de Kubernetes](https://cast.ai/reports/kubernetes-optimization-report/)
- [CNCF : enquête annuelle publiée en janvier 2026](https://www.cncf.io/reports/the-cncf-annual-cloud-native-survey/)
