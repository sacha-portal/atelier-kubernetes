# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom : Portal Sacha**
**Groupe : RS1**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > La commande renvoie 3 noeuds : les deux agents demandés k3d-lab-agent-(0/1), ainsi que le le noeud de contôle k3d-lab-server-0 (avec le rôle control-plane)
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >La commande `docker ps` renvoie un pod par noeud recensé (portant le même nom, avec comme image rancher/k3s), + un noeud de gestion de kubernetes k3d-lab-server1b (avec l'image de k3d-proxy)

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Trois services ont été créés :
   > \- service/web, qui gère l'accès à au pods via le port 80 de la machine
   > \- deployment.apps/web, chargé de déployer les pods
   > \- replicaset.apps/web-68d995574f, qui est chargé de contrôler la bonne santé des pods webs et de fixer les règles d'existence de ces pods.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >Après la suppression, nous voyons les informations de statuts "Terminating" s'écrire (puis en "Completed" une fois terminée), ainsi qu'un second pod avec un postfix totalement différent qui se crée, avec les statuts "Pending", "ContainerCreating" et "Running"

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Le message d'accueil n'est pas sauvegardé après suppression du pod, puisque l'image utilisé à la création ne contient pas ce texte
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Le port forward n'a plus le pod de destination (puisque celui-ci a changé), donc il renvoie vers du vide

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > kubectl create instancie les éléments définis comme des éléments nouveaux (avec les tags définis), et kubectl apply met à jour les informations et les appliques aux objets qui ont été créés par la première commande
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le `selector` permet de définir au .yaml un filtre de recherche, qui permet à Kubernetes de cibler que certains éléments, ici uniquement les applications qui s'appellent "site". S'il n'y a aucun pod, alors il ne s'applique à rien.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   > Les 3 réplicas se trouvent dans des noeuds différents : ils sont respectivement dans le server 0, l'agent 0 et l'agent 1
   NAME                   READY   STATUS    RESTARTS   AGE     IP           NODE               NOMINATED NODE   READINESS GATES
site-f4d9c4479-25xbw   1/1     Running   0          6m30s   10.42.1.6    k3d-lab-server-0   <none>           <none>
site-f4d9c4479-vl5wp   1/1     Running   0          6m35s   10.42.2.13   k3d-lab-agent-0    <none>           <none>
site-f4d9c4479-zv8dr   1/1     Running   0          6m21s   10.42.0.7    k3d-lab-agent-1    <none>           <none>

10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le pod défaillant avait un statut "ImagePullBackOff", indiquant que le pull a échoué. On pouvait aussi l'obtenir en faisant kubectl describe pod -A -l name="site-5fd64d499-t876f"
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Le site était inaccessible, mais je pense qu'il doit rester accessible. Je ne saurais pas expliquer pourquoi /shrug

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >https://urban-orbit-g954xqwvj69hw5v-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >Portainer et kubectl parlent au même composant, càd les deployments / services / pods mario
   kubectl get deployments -A
   NAMESPACE     NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
   default       mario                    1/1     1            1           2m51s
   kubectl get pods
   NAME                     READY   STATUS    RESTARTS   AGE
   mario-5cfb955858-zsxrm   1/1     Running   0          3m22s

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
