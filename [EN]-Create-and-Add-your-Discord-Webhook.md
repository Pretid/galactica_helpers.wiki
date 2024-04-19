# Create and Add your Discord Webhook


## Step-by-Step Guide

>[!NOTE]
> Skip this step if you already have your own server.

**Creating your own Discord Server**


1. Click the `Add a Server` Button.

![1 - Create Server](https://github.com/Pretid/galactica_helpers/assets/165216797/e2f1a731-837a-49a8-9cbb-f2e8a7aa8131)
---
2. Click the `Create My Own` Button.

![2 - Create Server](https://github.com/Pretid/galactica_helpers/assets/165216797/9ffe0184-11ee-44c5-bb89-6b269b3a1fb3)
---
3. Choose the name of your server and Click the `Create` button.

![3 - Create Server](https://github.com/Pretid/galactica_helpers/assets/165216797/b3b36642-3da8-4255-b2c0-38f0494c9c24)
---

**Creating a new Channel in your Discord Server**

4. Click the `Create Channel` button.

![4 - Create Channel](https://github.com/Pretid/galactica_helpers/assets/165216797/eb829116-4b09-4d2b-822e-45a4e1f888e0)
---

5. Set the channel to be `Text`, set the `Channel Name` and click the `Create Channel` button.

![5 - Create Channel](https://github.com/Pretid/galactica_helpers/assets/165216797/43ba2e96-1f2f-41a4-be25-7306ff1d1634)
---

**Creating the Discord Webhook**

6. On your newly created `galactica-alerts` channel, click the icon to `Edit Channel`.

![6 - Edit Channel](https://github.com/Pretid/galactica_helpers/assets/165216797/55111593-3fb8-4ebb-8833-90d746558bce)
---
7. Click the `Integrations` tab.

![7 - Integrations](https://github.com/Pretid/galactica_helpers/assets/165216797/7ab4c242-e548-43f7-b8fb-21056ca80b6c)
---
8. Click the `Create Webhook` button.

![8 - Create Webhook](https://github.com/Pretid/galactica_helpers/assets/165216797/e1db7b3e-597f-4098-9ca2-7de04d2086b4)
---
9. This will create a new `Spidey Bot` (highlighted in orange)

![9 - Create Webhook](https://github.com/Pretid/galactica_helpers/assets/165216797/f6ca500e-8509-4f55-a62a-ddb7a6aae8d6)
---
10. Set the name of the webhook and channel and `Save your changes`

![10 - Create Webhook](https://github.com/Pretid/galactica_helpers/assets/165216797/780387d6-46d1-46d6-af01-8b94e2942b37)
---

11. Click the `Copy Webhook URL` button to copy the webhook URL.

![11 - Copy Webhook URL](https://github.com/Pretid/galactica_helpers/assets/165216797/7b61dedb-708f-4b42-954a-d1c98dfaf16d)
---
12. Head over to your Galactica Node SSH Client and use your favorite text editor to edit your `$HOME/.bash_profile`

```bash
# Use your preferred text editor (vi, vim, nano, etc...)

vim $HOME/.bash_profile
```
```bash
# $HOME/.bash_profile
# Paste your Discord Webhook URL into the following variable
export GN_DISCORD_WEBHOOK="PASTE YOUR DISCORD WEBHOOK URL HERE" 
```

Example:

![12 - BASHRC](https://github.com/Pretid/galactica_helpers/assets/165216797/efde03ec-7fe9-4478-979a-5f09d76fd548)

You're ready to use the Discord Webhook for any monitoring alerts on your Galactica Node!



