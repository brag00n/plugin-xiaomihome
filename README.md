# plugin-xiaomihome

Plugin **Xiaomi Home** pour Jeedom (Aqara, Yeelight, appareils Wi-Fi Xiaomi) : fork maintenu pour fonctionner
sur **Debian 12 (Bookworm, Python 3.11)** tout en restant utilisable sur les systèmes plus anciens
(Debian 11, Python 3.9).

- Auteurs d'origine : **lunarok**, **sarakha63** (licence AGPL), version de base `2022-06-06`.
- Point de départ de ce dépôt : [titof2375/jeedom-xiaomihome-fixed](https://github.com/titof2375/jeedom-xiaomihome-fixed)
  (`master`, 2026-07-19), importé tel quel dans le premier commit.
- Fil de la communauté : [Rendre le plugin XiaomiHome fonctionnel sous Debian 12](https://community.jeedom.com/t/rendre-le-plugin-xiaomihome-fonctionnel-sous-debian-12/130576).

## Ce que ce fork change

| Sujet | Détail |
|---|---|
| Démon | Lancé avec `system::getCmdPython3()` : le venv du plugin sur Debian 12+, `python3` sur un système plus ancien (déjà dans la base) |
| Fuites mémoire | `resources/xiaomihomed/jeedom/jeedom.py` : un seul thread d'envoi au lieu d'un `threading.Timer` recréé à chaque cycle |
| Installation des dépendances | Format de journal et suivi de progression identiques aux autres plugins ; pas d'installation `pip3` dans le Python système sur Debian 12+ |
| Ancien système | Sans le fichier `EXTERNALLY-MANAGED` (avant Debian 12), les scripts d'origine sont utilisés, inchangés |

## Installation

Dans Jeedom : *Réglages > Système > Configuration > Mises à jour/Market*, activer GitHub, puis
*Plugins > Gestion des plugins > + Plugin > Source GitHub* : utilisateur `brag00n`, dépôt `plugin-xiaomihome`, branche `master`.

## Si le démon ne démarre pas

Le venv du plugin peut être corrompu (paquets avec métadonnées invalides). Le supprimer puis relancer
les dépendances depuis l'interface :

```bash
sudo rm -rf /var/www/html/plugins/xiaomihome/resources/python_venv
```
