# a) Pourquoi des commits atomiques ?
Un commit atomique ne contient qu'un seul changement logique. L'historique
devient lisible, on peut relire, tester, annuler (revert) ou déplacer
(cherry-pick) une modification précise sans toucher au reste, et retrouver
plus facilement l'origine d'un bug.

# b) Pourquoi avoir choisi cette commande pour l'annulation ?
Le commit étant déjà publié et récupéré par les autres, je ne devais pas
réécrire l'historique. git revert ajoute un commit inverse : l'erreur est
corrigée, mais l'historique reste intact et sûr pour tout le monde.

# c) Différence entre git revert et git reset --hard ?
git revert conserve tous les commits, crée un nouveau commit qui annule les effets d'un commit précédent :
l'historique est conservé, donc c'est le plus approprié pour des commits déjà publiés.
git reset --hard déplace la branche vers un ancien commit et écrase les
fichiers du répertoire de travail : cela réécrit l'historique et fait perdre
les modifications non commitées, donc à éviter sur une branche partagée.
