# envforge

**Une merge request ouverte, un environnement complet créé. Une merge request fermée, plus rien à nettoyer.**

Un environnement de test partagé fait attendre les développeurs. Un environnement permanent par personne coûte cher et reste souvent inutilisé. envforge crée un environnement Kubernetes isolé pour chaque merge request, puis le supprime automatiquement.

> **État : conception.** Le cahier des charges est rédigé, le développement n'a pas commencé.

Le besoin, les exigences et les critères de réussite sont dans le [cahier des charges](docs/cahier-des-charges.md).

## Architecture prévue

```mermaid
flowchart LR
    tf[Terraform] -->|installe| argo
    dev[Merge request<br/>avec label preview] --> ci[GitLab CI<br/>tests et image]
    ci --> registry[(Registre)]
    argo[Argo CD<br/>ApplicationSet] -->|observe| dev
    subgraph cluster[Cluster k3d]
        argo --> env1[Environnement MR 12<br/>quota et réseau isolé]
        argo --> env2[Environnement MR 15<br/>quota et réseau isolé]
        prom[Prometheus et Grafana]
    end
    registry --> env1
    registry --> env2
    env1 -.-> prom
    env2 -.-> prom
```

Terraform installe la plateforme. Argo CD observe les merge requests, puis crée, met à jour et supprime les environnements.

## Cycle de vie d'un environnement

1. Le développeur ajoute le label `preview` à sa merge request.
2. Le pipeline teste le code et publie l'image.
3. Argo CD crée un namespace avec quota et règles réseau, puis y déploie l'application.
4. L'URL est publiée dans la merge request.
5. Chaque nouveau commit met l'environnement à jour.
6. La fermeture, ou 48 heures sans commit, supprime tout.

## Choix techniques

| Choix | Raison |
| --- | --- |
| Argo CD plutôt que `kubectl` dans le pipeline | Le pipeline n'a pas besoin d'accéder au cluster |
| Un namespace par environnement | Plus rapide et plus léger qu'un cluster par environnement |
| Quotas et règles réseau obligatoires | Un environnement défaillant ne gêne pas les autres |
| Cluster local k3d | Projet reproductible par tous, sans facture cloud |

## Mesures visées

| Indicateur | Cible | Mesuré |
| --- | --- | --- |
| Création d'un environnement | Moins de 5 min | À venir |
| Suppression après fermeture | Moins de 5 min | À venir |
| Environnements simultanés | 3 au minimum | À venir |
| Ressources oubliées | 0 | À venir |

## Feuille de route

- [x] Cahier des charges
- [ ] Plateforme créée par Terraform
- [ ] Un environnement créé et supprimé avec une merge request
- [ ] Isolation, quotas et nettoyage après inactivité
- [ ] Tableau de bord Grafana et mesures
- [ ] Vidéo de démonstration

## Auteur

Vaneck Minla'a Dongmo Mintidem, étudiant ingénieur à l'Université de Technologie de Troyes, orienté DevOps et Cloud.
