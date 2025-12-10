## Activer DHCP snooping sur les switches pour contrôler le trafic DHCP, limiter quels ports peuvent envoyer des requêtes

## Configurer la sécurité de port (port security) pour limiter le nombre de MAC par port

## Se protéger d’un rogue DHCP server (ROGUE-01) : 
 ### Activer DHCP snooping et marquer les ports “trusted” uniquement pour les ports où se trouvent les vrais serveurs DHCP, en laissant tous les autres ports en “untrusted” pour bloquer les réponses DHCP malveillantes.

 ### Mettre des IP statiques ou des réservations fixes pour les équipements critiques (routeurs, serveurs, équipements d’administration) afin de ne pas dépendre de DHCP sur ces éléments.