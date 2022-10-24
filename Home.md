Welcome to the DockerSecurity wiki!
# Sujet
Je souhaite travailler sur la sécurisation de Docker. Mon but est d'utiliser les bonnes pratiques de sécurité vues en cours afin de sécuriser un environnement Docker. 

Je vais commencer par sécuriser l'hôte. J'utilise ubuntu server comme système d'exploitation. Pour avoir un point de référence, j'utilise Lynis un programme d'audit open source qui à la fin de son analyse donne un score de la sécurité du système sur 100.

![Version de Lynis utilisée](https://imgur.com/FxdhTov.png)

![Score de base d'Ubuntu Server](https://i.imgur.com/SJMttrR.png)


Je commence par sécuriser mes accès (SSH), pour ce faire j'ai généré une paire de clé RSA de 4096 bits en utilisant Puttygen. Cette paire de clé me permettra de m'authentifier. J'enregistre la clé privé sur mon ordinateur tandis que je copie la clé publique sur mon serveur. Une fois ma paire de clés mise en place, j ai pu réduire la surface d'attaque de mon serveur (configuration SSH ci jointe). J'ai donc changé le port de base, enlevé l'authentification par mot de passe et l'authentification root, limité le nombre d'utilisateurs simultanés, utiliser un utilisateur avec des droits limités.

![Configuration SSH](https://imgur.com/La5mz77.png)
![Configuration SSH suite ](https://imgur.com/tWfOxwC.png)

J'ai également configuré fail2ban avec une jail ssh pour bannir les ip qui tenteraient de se connecter de manière répétée.

J'ai ensuite installé un firewall. J'ai gardé iptables, cependant, j'ai installé la version persistente (netfilter-persistent) pour ne pas devoir redémarré le service manuellement après un reboot.

![Configuration iptables (netfilter-persistent)](https://imgur.com/gUkPRJn.png)   

