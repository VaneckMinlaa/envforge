# Cahier des charges : envforge

**Environnements Kubernetes éphémères à la demande**

| | |
| --- | --- |
| Porteur | Vaneck Minla'a Dongmo Mintidem |
| Version | 1.0, 22 décembre 2026 |
| Période visée | 18 janvier – 14 février 2027 |
| Budget | 0 € : cluster local et offre gratuite de GitLab |

## 1. Contexte et besoin

Quand plusieurs développeurs partagent un seul environnement de test, ils s'attendent les uns les autres et se bloquent mutuellement. À l'inverse, des environnements permanents pour chacun coûtent cher et restent souvent inutilisés.

Le gaspillage est réel : l'éditeur Cast AI mesure [8 % d'utilisation moyenne du processeur](https://cast.ai/reports/kubernetes-optimization-report/) dans les clusters Kubernetes qu'il analyse. Cast AI vend une solution d'optimisation, ce chiffre est donc à prendre comme un ordre de grandeur.

## 2. Objectif

Donner à chaque merge request son propre environnement complet, accessible par une URL, et le supprimer automatiquement quand il ne sert plus.

## 3. Périmètre

**Inclus :** la création de la plateforme par le code, le cycle de vie complet des environnements, leur isolation, leurs limites de ressources et leur supervision.

**Exclu :** la production, une interface web de gestion et la copie de données réelles.

L'application de démonstration sera d'abord légère (podinfo). Online Boutique pourra la remplacer si la mémoire disponible le permet.

## 4. Exigences fonctionnelles

| N° | Exigence | Priorité | Critère d'acceptation |
| --- | --- | --- | --- |
| F1 | Créer un environnement pour une merge request | Obligatoire | L'ajout du label `preview` suffit |
| F2 | Donner une URL unique | Obligatoire | L'URL est publiée en commentaire de la merge request |
| F3 | Mettre à jour l'environnement | Obligatoire | Un nouveau commit est déployé sans action manuelle |
| F4 | Supprimer à la fermeture | Obligatoire | Aucune ressource ne reste après la fusion ou la fermeture |
| F5 | Supprimer après inactivité | Obligatoire | Un environnement sans commit depuis 48 heures est retiré |
| F6 | Isoler les environnements | Obligatoire | Un environnement ne peut pas contacter celui d'à côté |
| F7 | Limiter les ressources | Obligatoire | Un quota de CPU et de mémoire est appliqué à chacun |
| F8 | Suivre l'usage | Souhaitable | Un tableau Grafana montre les environnements actifs et leur consommation |

## 5. Exigences techniques

| N° | Exigence |
| --- | --- |
| T1 | Plateforme recréée de zéro avec Terraform, sans étape manuelle cachée |
| T2 | État Terraform distant et verrouillé |
| T3 | Déploiements réalisés par Argo CD, jamais par `kubectl` depuis le pipeline |
| T4 | Droits limités au strict nécessaire pour le pipeline et Argo CD |
| T5 | Aucun secret en clair dans le dépôt |
| T6 | Modules Terraform documentés et contrôlés dans le pipeline (`fmt`, `validate`, `plan`) |

**Outils :** GitLab CI, Terraform, k3d, Argo CD (ApplicationSet), Helm, Traefik, Prometheus, Grafana.

**Répartition des rôles :** Terraform installe la plateforme. Argo CD crée et supprime les environnements en observant les merge requests.

## 6. Scénarios de test

| Scénario | Résultat attendu |
| --- | --- |
| Ouvrir une merge request avec le label | Environnement accessible par son URL |
| Ouvrir trois merge requests en même temps | Trois environnements indépendants |
| Appeler un environnement depuis un autre | Connexion refusée |
| Dépasser le quota de mémoire | Pod refusé, autres environnements intacts |
| Fermer la merge request | Environnement et volumes supprimés |
| Détruire puis recréer la plateforme | Retour à un état fonctionnel par le code |

## 7. Indicateurs

Les cibles seront comparées aux mesures réelles à la fin du projet.

| Indicateur | Cible |
| --- | --- |
| Création d'un environnement | Moins de 5 minutes |
| Suppression après fermeture | Moins de 5 minutes |
| Environnements simultanés | 3 au minimum |
| Ressources oubliées après suppression | 0 |
| Heures d'environnement évitées par rapport à des environnements permanents | À mesurer sur une semaine |

## 8. Livrables

- Modules Terraform de la plateforme
- Chart Helm et configuration Argo CD
- Pipeline GitLab CI et tâche de nettoyage planifiée
- Tableau de bord Grafana versionné
- Résultats des tests et tableau des mesures
- README et vidéo de démonstration de moins de deux minutes

## 9. Planning

| Jalon | Contenu | Date visée |
| --- | --- | --- |
| J1 | Plateforme créée par Terraform | 24 janvier |
| J2 | Un environnement créé et supprimé avec une merge request | 31 janvier |
| J3 | Isolation, quotas et nettoyage après inactivité | 7 février |
| J4 | Supervision, mesures, documentation et vidéo | 14 février |

## 10. Risques

| Risque | Réponse prévue |
| --- | --- |
| Mémoire insuffisante sur le PC | Application légère, quotas stricts, trois environnements au maximum |
| Les runners partagés de GitLab n'accèdent pas au cluster local | Argo CD vient chercher les changements ; runner local si nécessaire |
| Suppression incomplète | Contrôle automatique des ressources restantes après chaque suppression |
| URL accessible seulement en local | Le préciser dans le README et montrer le fonctionnement en vidéo |
