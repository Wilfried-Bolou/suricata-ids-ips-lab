 Notes de configuration Suricata (Ubuntu Server)

 1. Paramètres clés dans `/etc/suricata/suricata.yaml`
* Réseau protégé (`HOME_NET`) : Définir le sous-réseau local du laboratoire (`192.168.0.0/24`).
* Interface d'écoute (`af-packet`) :** Configurée sur `enp0s3` (interface active de la VM Ubuntu Server).
* Fichier de règles personnalisées : Ajout de `- local.rules` sous la section `rule-files:` et copie des règles dans `/etc/suricata/rules/local.rules`.

2. Commandes d'exécution (Mode IDS - Détection)

 Test de validité de la configuration et des règles
sudo suricata -T -c /etc/suricata/suricata.yaml -S /etc/suricata/rules/local.rules

 Lancement en écoute active sur enp0s3
sudo suricata -i enp0s3 -S /etc/suricata/rules/local.rules -v

 Consultation des alertes en temps réel
tail -f /var/log/suricata/fast.log


 3. Commandes d'exécution (Mode IPS - Blocage actif via NFQUEUE)
 Passer la règle ICMP en mode blocage (drop)
sudo sed -i 's/^alert icmp/drop icmp/' /etc/suricata/rules/local.rules

 Rediriger le trafic entrant vers la file noyau NFQUEUE 0
sudo iptables -I INPUT -j NFQUEUE --queue-num 0

 Démarrer Suricata en coupure (inline)
sudo suricata -c /etc/suricata/suricata.yaml -S /etc/suricata/rules/local.rules -q 0

 Nettoyage des règles pare-feu après le test
sudo iptables -F

