# Scenario Make : Gmail vers Slack avec condition

## Objectif

Lorsque vous recevez un mail sur Gmail :
- **Si le mail contient** "Make Integromat" → envoyer le contenu du mail sur Slack
- **Sinon** → envoyer "ERREUR" sur Slack

---

## Pre-requis

- Un compte [Make](https://www.make.com/) (gratuit suffit)
- Un compte Google (Gmail)
- Un compte Slack avec accès a un workspace

---

## Etape 1 : Creer un nouveau scenario

1. Connectez-vous a Make
2. Cliquez sur **Scenarios** dans le menu de gauche
3. Cliquez sur **Create a new scenario**
4. Vous arrivez sur l'editeur visuel (canvas)

---

## Etape 2 : Ajouter le module Gmail (Trigger)

1. Cliquez sur le **+** au centre du canvas
2. Recherchez **Gmail**
3. Selectionnez le module **Watch Emails**
4. Configurez la connexion :
   - Cliquez sur **Add** pour connecter votre compte Google
   - Autorisez Make a acceder a votre compte Gmail
5. Parametres du module :
   - **Folder** : INBOX
   - **Filter type** : All emails (ou Simple filter si vous voulez filtrer)
   - **Maximum number of results** : 1 (pour les tests)
6. Cliquez sur **OK**

---

## Etape 3 : Ajouter un Router

Le Router permet de creer des branches conditionnelles (comme un "if/else").

1. Cliquez sur le **+** apres le module Gmail
2. Recherchez **Router** (dans Flow Control)
3. Ajoutez-le — deux branches apparaissent

---

## Etape 4 : Branche 1 — Le mail contient "Make Integromat"

### 4.1 Configurer le filtre

1. Cliquez sur la **ligne pointillee** entre le Router et la premiere branche
2. Nommez le filtre : `Contient Make Integromat`
3. Configurez la condition :
   - **Condition** : `Text content` (corps du mail)
   - **Operator** : **Contains (case insensitive)**
   - **Value** : `Make Integromat`
4. Cliquez sur **OK**

### 4.2 Ajouter le module Slack

1. Cliquez sur le **+** de cette branche
2. Recherchez **Slack**
3. Selectionnez **Create a Message** (ou **Send a Direct Message**)
4. Connectez votre compte Slack
5. Parametres :
   - **Channel / User** : votre propre utilisateur Slack (message a vous-meme)
   - **Text** : utilisez le mapping dynamique pour inserer le contenu du mail :
     ```
     Nouveau mail de : {{1.from.address}}
     Objet : {{1.subject}}
     Contenu : {{1.textContent}}
     ```
6. Cliquez sur **OK**

---

## Etape 5 : Branche 2 — Le mail NE contient PAS "Make Integromat"

### 5.1 Configurer le filtre (fallback)

1. Cliquez sur la **ligne pointillee** de la deuxieme branche
2. Nommez le filtre : `Ne contient PAS Make Integromat`
3. Configurez la condition :
   - **Condition** : `Text content`
   - **Operator** : **Does not contain (case insensitive)**
   - **Value** : `Make Integromat`
4. Cliquez sur **OK**

### 5.2 Ajouter le module Slack

1. Cliquez sur le **+** de cette branche
2. Recherchez **Slack**
3. Selectionnez **Create a Message**
4. Parametres :
   - **Channel / User** : votre propre utilisateur Slack
   - **Text** : `ERREUR`
5. Cliquez sur **OK**

---

## Etape 6 : Tester le scenario (Run Once)

1. Cliquez sur **Run once** en bas a gauche du canvas
2. Envoyez-vous un mail de test **avec** "Make Integromat" dans le corps
3. Verifiez que le contenu du mail arrive sur Slack
4. Relancez avec un mail **sans** "Make Integromat"
5. Verifiez que "ERREUR" arrive sur Slack

---

## Etape 7 : Activer le scenario (Scheduling)

1. En bas a gauche, activez le **toggle ON/OFF** (le bouton passe au vert)
2. Configurez la frequence d'execution :
   - Cliquez sur l'horloge a cote du module Gmail
   - Choisissez l'intervalle (ex : toutes les 15 minutes)
3. Le scenario tournera desormais automatiquement

---

## Schema du scenario

```
[Gmail: Watch Emails]
        |
    [Router]
       / \
      /   \
     /     \
Filtre:    Filtre:
Contient   Ne contient pas
"Make      "Make Integromat"
Integromat"
    |           |
[Slack:      [Slack:
 Envoyer     Envoyer
 contenu     "ERREUR"]
 du mail]
```

---

## Fonctionnalites Make explorees dans ce scenario

| Fonctionnalite       | Description                                              |
|-----------------------|----------------------------------------------------------|
| **Trigger (Watch)**   | Declenche le scenario a chaque nouveau mail              |
| **Router**            | Cree des branches conditionnelles                        |
| **Filtres**           | Definit des conditions sur chaque branche                |
| **Mapping dynamique** | Insere des donnees d'un module dans un autre (ex: `{{1.subject}}`) |
| **Run once**          | Execute le scenario une seule fois pour tester           |
| **Scheduling**        | Active le scenario en continu avec un intervalle defini  |
| **Connexions**        | Authentification OAuth vers Gmail et Slack               |

---

## Blueprint JSON (importable dans Make)

Pour importer ce scenario directement dans Make :
1. Allez dans **Scenarios** > **Import Blueprint**
2. Collez le JSON ci-dessous

```json
{
  "name": "Gmail vers Slack avec condition",
  "flow": [
    {
      "id": 1,
      "module": "gmail:WatchEmails",
      "version": 2,
      "parameters": {
        "folder": "INBOX",
        "maxResults": 1
      },
      "mapper": {}
    },
    {
      "id": 2,
      "module": "builtin:BasicRouter",
      "routes": [
        {
          "label": "Contient Make Integromat",
          "filter": {
            "name": "Contient Make Integromat",
            "conditions": [
              [
                {
                  "a": "{{1.textContent}}",
                  "b": "Make Integromat",
                  "o": "text:contains:ci"
                }
              ]
            ]
          },
          "flow": [
            {
              "id": 3,
              "module": "slack:CreateMessage",
              "version": 2,
              "mapper": {
                "channel": "votre-channel-ou-DM",
                "text": "Nouveau mail de : {{1.from.address}}\nObjet : {{1.subject}}\nContenu : {{1.textContent}}"
              }
            }
          ]
        },
        {
          "label": "Ne contient PAS Make Integromat",
          "filter": {
            "name": "Ne contient PAS Make Integromat",
            "conditions": [
              [
                {
                  "a": "{{1.textContent}}",
                  "b": "Make Integromat",
                  "o": "text:notContains:ci"
                }
              ]
            ]
          },
          "flow": [
            {
              "id": 4,
              "module": "slack:CreateMessage",
              "version": 2,
              "mapper": {
                "channel": "votre-channel-ou-DM",
                "text": "ERREUR"
              }
            }
          ]
        }
      ]
    }
  ]
}
```

---

## Depannage

| Probleme                        | Solution                                                |
|----------------------------------|---------------------------------------------------------|
| Gmail ne detecte pas les mails   | Verifiez que le filtre est sur "All emails" et relancez |
| Erreur de connexion Slack        | Reinstallez la connexion Slack dans Make                 |
| Le filtre ne fonctionne pas      | Verifiez la casse : utilisez "case insensitive"         |
| Scenario ne se declenche pas     | Verifiez que le scheduling est active (toggle ON)        |
