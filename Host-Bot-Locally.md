<h2>Local SETUP</h2>

---

```
You need 2 devices to build the Elsa Wa-Bot!
You will do the process from the second device. 
You will only scan QR code with the first device.
I mean by the first device is you want to install the Elsa Wa-Bot.
```
---
<h4>1. Required Softwares ;</h4>
If you are using android ; Download the [Termux](https://play.google.com/store/apps/details?id=com.termux)<br>
IOS users can start with online method. The rest of the article writes transactions.<br>

If you are using pc to setup Elsa Wa-Bot ; Open the “Powershell” with administrator.<br>

---

<h4>2. Let's paste the codes ;</h4>

_Termux:_

```
apt update && apt upgrade
pkg upgrade -q -y
apt install nodejs --fix-missing -qq -yy
pkg install git -qq -y
git clone https://github.com/mu-fazil-vk/whatsapp-bot
cd whatsapp-bot
npm install
node index.js
```
_IOS:_

`IOS Devices don't support yet`

Windows 10:
Download [Git](https://git-scm.com/downloads) and [Node js](https://nodejs.org/en/download/)

```
git clone https://github.com/mu-fazil-vk/whatsapp-bot
cd whatsapp-bot
npm install
node index.js
```

If it asks you questions like Y/N, write Y to all of them. If all transactions are works perfectly, you will see a QR code. You need to scan this QR code in WhatsApp application. The process is very simple;

---

<h4>3. Open the WhatsApp. Let's click on the three points above. Then choose WhatsApp Web.</h4>

![](https://camo.githubusercontent.com/346cf0314dde6d95fd1395371fc837da83d5d888db9f06debf22ade8aad681a8/68747470733a2f2f692e68697a6c69726573696d2e636f6d2f584e3261714a2e6a7067)

Scan the QR Code; It will then give us a long secret code. This is a String Session to connect bot with WhatsApp. Let's paste it.

---

Your bot is ready! You can type `!help` to get information about commands.

```
Remember, the bot is open source!
You are responsible for all changes!
Bot is just an infrastructure!
```
