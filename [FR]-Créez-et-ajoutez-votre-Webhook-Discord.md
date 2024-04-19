# Créez et ajoutez votre Webhook Discord


## Guide Étape-par-Étape

>[!NOTE]
> Ignorez cette étape si vous avez déjà votre propre serveur Discord.

**Création de votre propre serveur Discord**

1. Cliquez sur le bouton `Ajouter un Serveur`.

![1 - Create Server](https://github.com/Pretid/galactica_helpers/assets/165216797/e2f1a731-837a-49a8-9cbb-f2e8a7aa8131)
---
2. Cliquez sur le bouton `Créer le mien`.

![2 - Create Server](https://github.com/Pretid/galactica_helpers/assets/165216797/9ffe0184-11ee-44c5-bb89-6b269b3a1fb3)
---
3. Choisissez le nom de votre serveur et cliquez sur le bouton `Créer`.

![3 - Create Server](https://github.com/Pretid/galactica_helpers/assets/165216797/b3b36642-3da8-4255-b2c0-38f0494c9c24)
---

**Création d'un nouveau salon sur votre serveur Discord**

4. Cliquez sur le bouton `Créer un salon`

![4 - Create Channel](https://github.com/Pretid/galactica_helpers/assets/165216797/eb829116-4b09-4d2b-822e-45a4e1f888e0)
---

5. Choisissez l'option `Texte`, choisissez votre `Nom du Salon` and cliquez sur le bouton `Créer un salon`.

![5 - Create Channel](https://github.com/Pretid/galactica_helpers/assets/165216797/43ba2e96-1f2f-41a4-be25-7306ff1d1634)
---

**Création du Webhook Discord**

6. Sur votre nouvelle chaîne `galactica-alerts`, cliquez sur l'icône pour `Modifier le salon`.

![6 - Edit Channel](https://github.com/Pretid/galactica_helpers/assets/165216797/55111593-3fb8-4ebb-8833-90d746558bce)
---
7. Cliquez sur l'onglet `Intégrations`.

![7 - Integrations](https://github.com/Pretid/galactica_helpers/assets/165216797/7ab4c242-e548-43f7-b8fb-21056ca80b6c)
---
8. Cliquez sur le bouton `Créer un webhook`.

![8 - Create Webhook](https://github.com/Pretid/galactica_helpers/assets/165216797/e1db7b3e-597f-4098-9ca2-7de04d2086b4)
---
9. Cela créera un nouveau `Spidey Bot` (en orange)

![9 - Create Webhook](https://github.com/Pretid/galactica_helpers/assets/165216797/f6ca500e-8509-4f55-a62a-ddb7a6aae8d6)
---
10. Choisissez le nom du webhook et du salon correct et n'oubliez pas de cliquez sur le bouton `Enregistrer les modifications`!

![10 - Create Webhook](https://github.com/Pretid/galactica_helpers/assets/165216797/780387d6-46d1-46d6-af01-8b94e2942b37)
---

11. Cliquer sur le bouton `Copier l'URL du webhook` pour copier l'URL du webhook.

![11 - Copy Webhook URL](https://github.com/Pretid/galactica_helpers/assets/165216797/7b61dedb-708f-4b42-954a-d1c98dfaf16d)
---
12. Rendez-vous sur votre client SSH de votre noeud Galactica et utilisez votre éditeur de text préféré pour modifier votre `$HOME/.bash_profile`

```bash
# Utilisez votre éditeur de texte préféré (vi, vim, nano, etc...)

vim $HOME/.bash_profile

```

```bash
# $HOME/.bash_profile 
# Collez votre URL Discord Webhook dans la variable suivante
export GN_DISCORD_WEBHOOK="COLLEZ VOTRE URL DISCORD WEBHOOK ICI" 
```


Exemple:

![12 - BASHRC](https://github.com/Pretid/galactica_helpers/assets/165216797/efde03ec-7fe9-4478-979a-5f09d76fd548)

Vous êtes prêt à utiliser le Webhook Discord pour toute alerte de monitoring sur votre nœud Galactica !



