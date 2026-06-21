# 🚨 Enterprise ToIP & SBC Modernization Lab
🔗 **GitHub Profile:** [github.com/melek-maalej](https://github.com/melek-maalej)

## 📖 Description
Projet d'ingénierie réseaux et télécoms simulant la modernisation d'une infrastructure de téléphonie d'entreprise. Ce laboratoire valide l'interconnexion sécurisée entre un IP-PBX hérité (Mitel) et une passerelle de communication unifiée (Microsoft Teams Phone via Direct Routing) en s'appuyant sur un Session Border Controller (SBC).

## 🏗️ Architecture du Répertoire (Production Layout)
Le laboratoire respecte une organisation sectorisée conforme aux exigences industrielles :
* **`config/`** : Fichiers de runtime actifs des cœurs de réseaux (Asterisk PBX, Kamailio Core).
* **`configs/`** : Directives de configuration et d'interopérabilité pour les SBC leaders du marché (AudioCodes, Oracle).
* **`captures/`** : Traces Wireshark (PCAP) de validation de la signalisation SIP.
* **`scenarios/`** : Fichiers XML descriptifs pour les injections de charge SIPp.
* **`reports/`** : Résultats bruts et synthèses d'analyses des tirs de charge.
* **`scripts/`** : Scripts d'automatisation des tests et de déploiement des conteneurs.

## 💼 Équivalences Constructeurs Établies (Oracle & AudioCodes)
Pour valider l'expertise exigée sur les environnements de production d'envergure, les règles de manipulation des en-têtes (Header Manipulation) appliquées par notre proxy SIP ont été traduites dans les syntaxes propriétaires des leaders du marché :
* **AudioCodes (Mediant Series)** : Implémentation via table *SIP Message Manipulation (SMM)* dans `configs/audiocodes/`.
* **Oracle (Acme Packet Net-Net)** : Implémentation via *Header Manipulation Rules (HMR)* dans `configs/oracle-acme/`.

## 🧪 Protocole de Recette et Résultats Absolus
L'infrastructure a été soumise à une phase d'homologation via injection de trafic SIP concurrent. 

### Commande de test (Conteneur éphémère de validation) :
```bash
docker run --rm -it --network enterprise-toip-sbc-modernization-lab_telecom-net andrius/sipp:latest sipp 172.20.0.20:5060 -sn uac -r 10 -l 50 -m 500 -aa
