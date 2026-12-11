# Pekavia pour Claude

*English below.*

Pekavia tient le plan stratégique d'une PME : objectifs, projets, tâches, mesures et leurs valeurs. Ce plugin branche Claude sur votre compte Pekavia et lui apprend à s'en servir : lire où en est le plan, le mettre à jour après une rencontre, faire entrer un plan écrit ailleurs, préparer un conseil d'administration.

## Ce que contient le plugin

- **Le connecteur Pekavia** (`https://mcp.pekavia.com/mcp`), le même que celui du répertoire des connecteurs de Claude.
- **Un skill**, `pekavia`, qui dit à Claude quand appeler Pekavia et comment : chercher avant d'écrire, ne rien inventer (ni échéance, ni responsable, ni cible), écrire par lots, et laisser la personne confirmer.

## Avant de commencer

- Un compte Pekavia, dans une organisation dont le forfait comprend le connecteur Claude (Équipe, PME, Entreprise, ou l'essai).
- Un administrateur de l'organisation l'allume dans Pekavia (Paramètres, Connecteurs, puis la carte « Connecteur Claude »), en lecture seule ou en lecture et écriture.
- Après l'ajout du plugin, connectez le connecteur Pekavia depuis l'onglet Connecteurs du plugin, puis connectez-vous avec votre compte Pekavia et choisissez les organisations que Claude pourra lire.

## Exemples

- « Où en sont nos objectifs de l'année ? »
- « On sort de la rencontre de chantier : la commande du fournisseur est livrée, et l'installation glisse au 15 novembre. »
- « Qu'est-ce qui attend ma confirmation ? »
- « Prépare le point de la semaine. »
- « Voici notre plan en tableau : fais-le entrer dans Pekavia. »

## Les données

- Le plugin lui-même ne stocke rien et n'envoie rien ailleurs : tout passe par le connecteur Pekavia, sur `mcp.pekavia.com`.
- Claude lit ce que vous voyez dans Pekavia, jamais plus, et jamais un élément confidentiel.
- Ce que Claude écrit entre tout de suite dans le plan. Un objectif, un projet ou une tâche ajoutés, un objectif changé et un retrait sont marqués « à confirmer », comme un lien proposé sur la carte stratégique ; le reste entre tel quel, avec l'historique. Presque tout se défait pendant 24 heures ; la réponse de Pekavia à chaque écriture dit ce qui se défait. Rien ne se supprime.
- Ce que Claude lit passe chez Anthropic sous votre compte Claude, selon votre contrat avec Anthropic.
- Politique de confidentialité : https://app.pekavia.com/privacy-policy
- Documentation : https://pekavia.com/connecteurs
- Soutien : soutien@pekavia.com

---

# Pekavia for Claude

Pekavia keeps a small business's strategic plan: objectives, projects, tasks, measures and their values. This plugin connects Claude to your Pekavia account and teaches it how to use it: see where the plan stands, update it after a meeting, bring in a plan written elsewhere, prepare a board meeting.

## What the plugin contains

- **The Pekavia connector** (`https://mcp.pekavia.com/mcp`), the same one listed in Claude's connector directory.
- **A skill**, `pekavia`, that tells Claude when and how to call Pekavia: search before writing, never invent a deadline, owner or target, write in batches, and let the person confirm.

## Before you start

- A Pekavia account, in an organization whose plan includes the Claude connector (Team, SMB, Enterprise, or the trial).
- An administrator of the organization turns it on in Pekavia (Settings, Connectors, then the "Claude connector" card), read only or read and write.
- After adding the plugin, connect the Pekavia connector from the plugin's Connectors tab, sign in with your Pekavia account, and choose the organizations Claude may read.

## Examples

- "Where do our objectives for the year stand?"
- "We just left the site meeting: the supplier order was delivered, and the installation slips to November 15."
- "What is waiting for my confirmation?"
- "Prepare this week's review."
- "Here is our plan as a table: bring it into Pekavia."

## Data

- The plugin itself stores nothing and sends nothing elsewhere: everything goes through the Pekavia connector, at `mcp.pekavia.com`.
- Claude reads what you can see in Pekavia, never more, and never a confidential item.
- What Claude writes enters the plan right away. A new objective, project or task, a changed objective and a withdrawal are marked "to confirm", as is a link proposed on the strategy map; everything else enters as is, with its history. Almost everything can be undone for 24 hours; Pekavia's answer to each write says what can be undone. Nothing is deleted.
- What Claude reads goes to Anthropic under your Claude account, under your agreement with Anthropic.
- Privacy policy: https://app.pekavia.com/privacy-policy
- Documentation: https://pekavia.com/connecteurs
- Support: soutien@pekavia.com
