**[EN](https://github.com/Master13011/Mailcow-HA/blob/main/README_en.md)** · FR

# 📬 Integration Mailcow pour Home Assistant

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Master13011&repository=Mailcow-HA&category=integration)
[![GitHub release](https://img.shields.io/github/v/release/Master13011/Mailcow-HA)](https://github.com/Master13011/Mailcow-HA/releases)
![Home Assistant](https://img.shields.io/badge/Home--Assistant-2026.11.0+-blue?logo=home-assistant)
![Custom Component](https://img.shields.io/badge/Custom%20Component-oui-orange)
![Licence GPL v3](https://img.shields.io/badge/Licence-GPL--3.0-green)

Intégration Home Assistant qui surveille votre serveur [Mailcow](https://mailcow.email/) (`mailcow-dockerized`) via son API : version, boîtes aux lettres, domaines, espace disque, état des conteneurs Docker, et disponibilité d'une mise à jour.

## ✨ En un coup d'œil

- 📊 **5 capteurs** : version, nombre de boîtes aux lettres, nombre de domaines, utilisation du disque `vmail` (en %), état des conteneurs.
- 🔔 **Entité de mise à jour** : vous indique quand une nouvelle version de Mailcow est publiée (informatif, l'installation reste manuelle).
- 🐳 **Santé des conteneurs en un coup d'œil** : `All Running` ou `Issues Detected`, avec le détail de chaque conteneur en attributs.
- 🔐 **Clé API en lecture seule** : un accès en lecture suffit.
- 🔒 **Certificat auto-signé accepté** : la vérification TLS peut être désactivée.
- 🌙 **Pause nocturne (option)** : suspend les vérifications entre 23h00 et 5h00.
- ⏱️ **Intervalle réglable** : de 1 minute à 24 heures (10 minutes par défaut).
- 🖥️ **Plusieurs serveurs** : ajoutez autant de serveurs Mailcow que vous voulez, chacun avec son propre appareil.
- 🔁 **Ré-authentification guidée** : si la clé API est révoquée, Home Assistant vous propose d'en saisir une nouvelle.
- 🌍 **Interface en français et en anglais** : les textes de configuration, d'erreur et les noms d'entités sont traduits.
- ⚙️ **Zéro YAML** : tout se règle depuis l'interface Home Assistant.

> ⚠️ **Limites connues**
> - L'entité de mise à jour est **informative** : elle n'installe rien.
> - Les horaires de la pause nocturne (23h00 → 5h00) ne sont pas modifiables.
> - L'URL du serveur ne peut pas être modifiée après coup : supprimez puis ajoutez de nouveau l'intégration.
> - Si l'une des 5 requêtes envoyées à Mailcow échoue, toutes les entités passent en « indisponible » jusqu'à la prochaine vérification réussie.
> - La dernière version de Mailcow est lue sur l'API publique de GitHub, au plus toutes les 6 heures : une nouvelle version peut apparaître avec un peu de retard.

## Sommaire

- [Installation](#installation)
- [Préparer Mailcow](#préparer-mailcow)
- [Configuration](#configuration)
- [Entités créées](#entités-créées)
- [Automatisations](#automatisations)
- [Mise à jour](#mise-à-jour)
- [Désinstaller](#désinstaller)
- [Bugs](#bugs)
- [Développement](#développement)

## Installation

> Nécessite Home Assistant **2026.11.0** ou plus récent (Python **3.14.2+**).

L'intégration est disponible dans HACS (Home Assistant Community Store).

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Master13011&repository=Mailcow-HA&category=integration)

<details>
    <summary>Cliquez ici pour afficher les instructions détaillées</summary>
    <ol>
        <li>Installation</li>
        <ul>
            <li>
                <u>Via HACS</u><br />
                <ol>
                    <li>Cliquer sur le badge ci-dessus (ouvre directement la fiche du dépôt dans HACS), ou ouvrir HACS manuellement et aller dans les Intégrations.</li>
                    <li>Chercher "Mailcow HA Custom" si vous n'êtes pas passé par le badge.</li>
                    <li>Cliquer sur le résultat puis sur "Télécharger".</li>
                </ol>
                Si l'intégration n'apparaît pas dans la recherche : trois points en haut à droite, "Dépôts personnalisés", ajouter <code>https://github.com/Master13011/Mailcow-HA</code> en type "Intégration".
            </li>
            <li>
                <u>Manuellement</u><br />
                Télécharger la <a href="https://github.com/Master13011/Mailcow-HA/releases">dernière release</a> au format ZIP et copier le dossier <code>mailcow_ha_custom</code> dans le répertoire <code>custom_components</code> de votre installation HA.
            </li>
        </ul>
        <li>Redémarrer HA pour qu'il charge l'intégration.</li>
        <li>Aller dans 'Paramètres > Appareils et services' et cliquer sur le bouton bleu '+ Ajouter une intégration'. Chercher 'Mailcow' et le sélectionner.</li>
    </ol>
</details>

## Préparer Mailcow

Depuis l'interface d'administration de Mailcow (`https://mail.votredomaine.fr/admin`), **activez l'API** et créez une clé. Un accès **en lecture seule** suffit : l'intégration n'effectue que des requêtes `GET`.

![Activer l'API dans Mailcow](https://github.com/user-attachments/assets/8ecac93c-2acd-457d-8170-57b99ddb9257)

La documentation de l'API de votre instance est disponible ici : `https://mail.votredomaine.fr/api/#/`

<details>
<summary>🔎 Requêtes effectuées par l'intégration</summary>

À chaque vérification, l'intégration envoie 5 requêtes en parallèle (en-tête `X-API-Key`, délai maximum de 15 secondes) :

| Requête | Utilisée pour |
| --- | --- |
| `GET /api/v1/get/status/version` | Capteur **Version** |
| `GET /api/v1/get/mailbox/all` | Capteur **Boîtes aux lettres** (nombre d'éléments) |
| `GET /api/v1/get/domain/all` | Capteur **Domaines** (nombre d'éléments) |
| `GET /api/v1/get/status/vmail` | Capteur **Utilisation Vmail** |
| `GET /api/v1/get/status/containers` | Capteur **Conteneurs** |

La dernière version publiée de Mailcow est lue séparément sur GitHub (`mailcow/mailcow-dockerized`), au plus toutes les 6 heures (nouvelle tentative après 15 minutes en cas d'échec).

</details>

> 💡 Si Home Assistant affiche « Clé API invalide ou droits insuffisants » alors que la clé est correcte, vérifiez dans les réglages de l'API Mailcow que l'adresse IP de Home Assistant est bien autorisée à utiliser l'API.

## Configuration

1. Aller dans **Paramètres > Appareils et services**.
2. Cliquer sur **+ Ajouter une intégration** et rechercher **Mailcow**.
3. Renseigner les champs :

| Champ | Description | Défaut |
| --- | --- | --- |
| URL de Mailcow | Adresse de votre serveur, par exemple `mail.mondomaine.fr`. Le `https://` est ajouté si besoin, le `/` final est retiré. | |
| Clé API | La clé créée dans l'interface d'administration. | |
| Vérifier le certificat TLS | À désactiver uniquement pour un certificat auto-signé. | activé |
| Désactiver la vérification la nuit | Met en pause les vérifications entre 23h00 et 5h00 (heure locale de Home Assistant). Les horaires ne sont pas modifiables. | désactivé |
| Intervalle de scan (minutes) | Fréquence d'interrogation de Mailcow, de 1 à 1440. | 10 |

Au moment de valider, l'intégration teste la connexion et la clé. Les erreurs possibles sont expliquées en clair : URL invalide, connexion impossible, clé API invalide ou droits insuffisants, certificat TLS non vérifiable.

<img width="408" height="448" alt="image" src="https://github.com/user-attachments/assets/4fe637fd-fb7c-46c2-8e9c-3361cdc0ecdb" />


> 💡 **Modifier les réglages plus tard**
> - **Pause nocturne et intervalle** : Paramètres > Appareils et services > Mailcow > **Configurer**. L'intégration se recharge automatiquement.
> - **Clé API et vérification TLS** : '...' > **Reconfigurer**.
> - **URL du serveur** : elle ne peut pas être modifiée. Supprimez puis ajoutez de nouveau l'intégration.

> 🌙 Quand la pause nocturne est activée, la toute première vérification (au démarrage de Home Assistant ou au rechargement) a toujours lieu, même de nuit. Pendant la nuit, les capteurs conservent leur dernière valeur.

## Entités créées

Tout est regroupé dans un appareil **Mailcow (votre-serveur)**, qui affiche la version de Mailcow et un lien vers l'interface d'administration. Les identifiants exacts dépendent de votre serveur : vérifiez-les dans **Outils de développement > États**.

### 📊 Capteurs (`sensor`)

| Entité | État | Attributs |
| --- | --- | --- |
| **Version** | Version installée (par exemple `2025-03a`) | |
| **Boîtes aux lettres** | Nombre de boîtes aux lettres | |
| **Domaines** | Nombre de domaines | |
| **Utilisation Vmail** | Pourcentage du disque utilisé (`%`) | `status`, `disk`, `used`, `total` |
| **Conteneurs** | `All Running`, `Issues Detected`, `No Data` ou `N/A` | Un attribut par conteneur, avec ses informations (dont `state`) |

- **Conteneurs** : `All Running` si tous les conteneurs sont `running`, `Issues Detected` si au moins un ne l'est pas, `No Data` si Mailcow ne renvoie aucun conteneur, `N/A` si la réponse est inattendue.
- **Utilisation Vmail** : le capteur alimente les statistiques à long terme de Home Assistant.

### 🔔 Mise à jour (`update`)

| Entité | Description |
| --- | --- |
| **Mise à jour** | Compare la version installée à la dernière version publiée sur GitHub. L'état est `on` quand une version plus récente existe, avec un lien vers ses notes de version. **Informative uniquement** : l'installation de la mise à jour se fait sur votre serveur. |

Les versions de Mailcow sont des dates (par exemple `2025-03a`, `2025-12b`) : la comparaison en tient compte, lettre de révision comprise.

## Automatisations

Quelques exemples d'automatisations possibles avec les entités créées (à adapter avec les identifiants de vos entités).

<details>
<summary>🔔 Exemple : notification quand une mise à jour de Mailcow est disponible</summary>

```yaml
automation:
  - alias: "Mailcow - mise à jour disponible"
    triggers:
      - trigger: state
        entity_id: update.mailcow_mail_example_fr_mise_a_jour
        to: "on"
    actions:
      - action: notify.mobile_app_mon_telephone
        data:
          title: "📬 Mailcow"
          message: >-
            Nouvelle version disponible :
            {{ state_attr('update.mailcow_mail_example_fr_mise_a_jour', 'latest_version') }}
            (installée : {{ state_attr('update.mailcow_mail_example_fr_mise_a_jour', 'installed_version') }}).
```

</details>

<details>
<summary>🐳 Exemple : alerte si un conteneur ne tourne plus</summary>

```yaml
automation:
  - alias: "Mailcow - conteneur en panne"
    triggers:
      - trigger: state
        entity_id: sensor.mailcow_mail_example_fr_conteneurs
        to: "Issues Detected"
        for: "00:05:00"
    actions:
      - action: notify.mobile_app_mon_telephone
        data:
          title: "🚨 Mailcow"
          message: >-
            Conteneur(s) à vérifier :
            {% for name, c in states.sensor.mailcow_mail_example_fr_conteneurs.attributes.items()
               if c is mapping and c.get('state') != 'running' %}
              {{ name }} ({{ c.get('state') }}){{ ', ' if not loop.last }}
            {% endfor %}
```

Le délai de 5 minutes évite une alerte pendant un redémarrage normal.

</details>

<details>
<summary>💾 Exemple : alerte quand le disque des boîtes aux lettres se remplit</summary>

```yaml
automation:
  - alias: "Mailcow - disque vmail presque plein"
    triggers:
      - trigger: numeric_state
        entity_id: sensor.mailcow_mail_example_fr_utilisation_vmail
        above: 90
    actions:
      - action: notify.mobile_app_mon_telephone
        data:
          title: "💾 Mailcow"
          message: >-
            Le disque vmail est utilisé à
            {{ states('sensor.mailcow_mail_example_fr_utilisation_vmail') }} %
            ({{ state_attr('sensor.mailcow_mail_example_fr_utilisation_vmail', 'used') }}
            sur {{ state_attr('sensor.mailcow_mail_example_fr_utilisation_vmail', 'total') }}).
```

</details>

<details>
<summary>📊 Exemple : carte de tableau de bord</summary>

```yaml
type: entities
title: Mailcow
entities:
  - entity: sensor.mailcow_mail_example_fr_version
  - entity: update.mailcow_mail_example_fr_mise_a_jour
  - entity: sensor.mailcow_mail_example_fr_conteneurs
  - entity: sensor.mailcow_mail_example_fr_utilisation_vmail
  - entity: sensor.mailcow_mail_example_fr_boites_aux_lettres
  - entity: sensor.mailcow_mail_example_fr_domaines
```

</details>

> ⚠️ Les identifiants d'entités changent selon l'adresse de votre serveur : remplacez `mail_example_fr` par le vôtre après vérification dans **Outils de développement > États**.

## Mise à jour

<details>
    <summary>Cliquez pour afficher les instructions de mise à jour</summary>
    <ol>
        <li>Mettre à jour les fichiers</li>
        <ul>
            <li>
                <u>Avec HACS</u><br>
                Dans le panneau HACS, une notification apparaît quand une nouvelle version est disponible. Suivre les instructions de HACS pour mettre à jour.
            </li>
            <li>
                <u>Manuellement</u><br>
                Télécharger la <a href="https://github.com/Master13011/Mailcow-HA/releases">dernière release</a> au format ZIP et copier le dossier <code>mailcow_ha_custom</code> dans <code>custom_components</code> pour écraser l'ancienne version.
            </li>
        </ul>
        <li>Redémarrer HA pour charger les modifications.</li>
    </ol>
</details>

La configuration des anciennes versions est migrée automatiquement : la clé API est conservée, la vérification TLS reste activée par défaut, et les entités existantes ne sont pas dupliquées.

## Désinstaller

<details>
    <summary>Cliquez pour afficher les instructions de désinstallation</summary>
    <ol>
        <li>
            <u>Supprimer Mailcow de HA :</u><br>
            Aller dans 'Paramètres > Appareils et services'. Dans la section Mailcow, cliquer sur le bouton '...', et sélectionner 'Supprimer'.
        </li>
        <li>Supprimer les fichiers</li>
        <ul>
            <li>
                <u>Avec HACS</u><br />
                Dans le panneau HACS, aller sur les intégrations et chercher 'Mailcow HA Custom'.
                Cliquer sur le bouton '...' et sélectionner 'Supprimer'.
            </li>
            <li>
                <u>Manuellement</u><br />
                Dans le répertoire <code>custom_components</code>, supprimer le répertoire <code>mailcow_ha_custom</code>.
            </li>
        </ul>
        <li>Redémarrer HA pour supprimer toutes les traces de l'intégration.</li>
    </ol>
</details>

## Bugs

Avant de créer un nouveau ticket de bug :

1. Vérifiez les warnings et erreurs sur la page [Logs](https://my.home-assistant.io/redirect/logs/).
2. Activez et consultez les **logs de débogage** de l'intégration (Paramètres > Appareils et services > Mailcow > '...' > Activer le mode debug). Voir la [documentation Home Assistant](https://www.home-assistant.io/docs/configuration/troubleshooting/#debug-logs-and-diagnostics).
3. Vérifiez les [tickets **ouverts et fermés**](https://github.com/Master13011/Mailcow-HA/issues?q=is%3Aissue).
4. Indiquez dans votre ticket votre version de Home Assistant et celle de Mailcow.

<details>
<summary>🩹 Problèmes fréquents</summary>

| Message ou symptôme | Cause probable |
| --- | --- |
| « URL invalide » | Vérifiez l'adresse : nom d'hôte et port éventuel, sans chemin superflu. |
| « Impossible de se connecter, vérifiez l'URL » | Serveur injoignable depuis Home Assistant, mauvais port, ou délai dépassé (15 secondes). |
| « Clé API invalide ou droits insuffisants » | Clé incorrecte ou révoquée, ou adresse IP de Home Assistant non autorisée dans les réglages de l'API Mailcow. |
| « Le certificat TLS n'a pas pu être vérifié » | Certificat auto-signé ou expiré : désactivez la vérification TLS dans **Reconfigurer** si c'est voulu. |
| Capteurs « indisponibles » | Mailcow ne répond plus ou une des 5 requêtes a échoué : consultez les logs. Si la clé est refusée, Home Assistant lance la ré-authentification. |
| Pas de nouvelle version détectée | La version est lue sur GitHub au plus toutes les 6 heures. |

</details>

## Développement

Compatible avec Home Assistant `2026.11+` (Python `3.14.2+`). Les tests s'exécutent avec **pytest** et `pytest-homeassistant`, sans aucun accès réseau (voir [`tests/README.md`](./tests/README.md)), sur Python 3.14 :

```bash
pip install -r requirements.txt
pytest -q
```

<details>
<summary>📁 Structure du projet</summary>

```
custom_components/mailcow_ha_custom/
├── __init__.py          # Mise en place et migration de la configuration
├── api.py               # Client API Mailcow
├── config_flow.py       # Configuration, ré-authentification, reconfiguration
├── const.py             # Constantes
├── coordinator.py       # Récupération des données (Mailcow + GitHub), pause nocturne
├── entity.py            # Entité de base et appareil
├── exceptions.py        # Exceptions spécifiques
├── options_flow.py      # Options (intervalle, pause nocturne)
├── sensor.py            # Capteurs
├── update.py            # Entité de mise à jour
├── util.py              # Fonctions utilitaires (versions, conteneurs, vmail)
└── strings.json / translations/
```

</details>

## 👨‍💻 Auteur

Développé par [Master13011](https://github.com/Master13011). Contributions bienvenues via **Pull Request** ou **Issues**.

## 📄 Licence

Distribué sous licence GNU GPL v3.
