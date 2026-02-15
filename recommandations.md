# Recommandations techniques

## Tests de charge

Suite à la mise en place de votre infrastructure dans un nouvel environnement cloud qui comprend plusieurs
nouvelles fonctionnalités, nous recommandons une phase de tests de charge avant la migration.

Ces tests de charges permettront d'affiner :
- Le scaling de la taille de chaque container
- Le scaling du nombre de pods (répliques du container) avec min et max
- Les seuils d'alertes pour chaque composant ou microservice

## Formation et transmission de connaissances

Afin de pouvoir maintenir et faire évoluer votre nouvelle infrastructure cloud, nous recommandons la
formation de ressources en interne.

Ces éléments de votre équipe tech pourront ainsi supporter les futurs déploiements et assurer le support 
de l'existant avec les différents leviers de monitoring et alerting mis en place.

## Equilibrage des charges & autoscaling

L'infrastructure proposée dans le document d'architecture met à disposition les outils
nécéssaire à l'équilibrage des charges dans le microservice 3.

Le paramétrage des outils et les seuils seront ajustés en partant de metriques
standards et en affinant avec la phase de test de charge.

## Observabilité et monitoring

### Containers

Afin de maintenir une vue sur vos containers, il est recommandé de monitorer les logs et les métriques
de ces derniers.
Pour les logs :
- Collecte des logs avec un agent (ex : Promtail)
- Centralisation des logs (ex : Loki)
Pour les métriques :
- Collecte des métriques avec un agent (ex : cAdvisor/kube-state-metrics)
- Centralisation des métriques (ex : Prometheus)

### Traffic API

Le point d'entrée de votre API web (load balancer et/ou api gateway) peut également fournir
des logs à forte valeur pour vous indiquer des requêtes fréquentes, lourdes, inattendues…

### Centralisation

Enfin, afin de visualiser le tout, un outil de dashboard/alerting (ex: Grafana)

## Alerting

Une fois vos applications sous monitoring, il est important de mettre en place
des alertes afin de permettre aux mainteneurs d'etre informé de l'état de santé de leurs services.

Le seuil des alertes à paramétrer est à affiner en fonction de vos services et de leur fonctionnement.
Pour ce faire, nous recommandons d'ajouter à vos phases de tests de charge l'intégration d'un set
d'alertes basiques que vous pourrez ajuster et fur et a mesure.

## CI / CD

Afin de faciliter vos processus de livraisons, nous recommandons la mise en place d'une pipeline CI/CD.
Les technologies les plus faciles à prendre pour vos équipes de developpement sont des pipelines
directement intégrés à leurs environnements de travail GIT type Gitlab ou Github.

Nous vous proposons un exemple de pipeline Gitlab dans le fichier example-gitlab-ci.yml.

Si vous souhaiter utiliser un autre outil, nous recommandons Jenkins, un outil open source
tres bien supporté et documenté.

## Hébergement

Les solutions proposées ci-dessus sont supportés par la plupart des fournisseurs de services cloud.

Nous vos préférences, nous pouvons vous recommander
- AWS: provider américain mondialement reconnu pour ses innovations de pointe
- Scaleway: provider européen avec ses propres datacenter et son large choix de solutions
