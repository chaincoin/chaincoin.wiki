## 1. Comment faire pour créer un masternode ?
Un masternode ne va pas seulement générer un revenu, il va aussi être très important pour le réseau Chaincoin. En conséquence, il est préférable de l'installer sur un périphérique qui sera connecté 24h/24-7j/7, et doté d'une adresse IP fixe. Idéalement, cela ne sera donc pas votre ordinateur de la maison. Nous vous recommandons fortement l'usage d'un VPS (Virtual Private Server), comme par exemple ce que proposent Vultr.com. Nous avons développé un guide écrit, ainsi qu'une série de vidéos, qui vous aideront à monter votre propre masternode. Il vous faudra une connaissance minimale de l'informatique avant de vous lancer dans cette manipulation. Il faudra aussi suivre le guide A LA LETTRE, en vérifiant que vous avez les bons fichiers et chemins URL (par exemple, `~/chaincoin` est bon, `~./chaincoin` ne l'est pas. `chaincoin.conf` est bon, `chaincoind.conf` ne l'est pas). Le guide en PDF est ici (en anglais) : How to Setup Masternodes (http://www.chaincoin.org/how-to-set-up-masternodes/). Les vidéos sont ici (aussi en anglais) : YouTube Guide to Chaincoin Masternodes (http://youtube.com/ChainCoin/).

## 2. Que faire si je rencontre un problème ?
D'abord, vérifier que les étapes ont toutes été suivies à la lettre. Si vous utilisez le PDF, regardez aussi les vidéos, et vice-versa. Il se pourrait que vous ayez manqué une étape, ou fait une faute de frappe. Ensuite, n'oubliez pas que les actions que vous effectuez depuis le serveur peuvent prendre du temps. Si vous ne parvenez toujours pas à résoudre votre problème, vous pouvez contacter l'équipe Slack, en cliquant ici (https://chaincoin-slack.herokuapp.com/). Rendez vous ensuite dans le channel `#support`.

## 3. Est-il possible de lancer plusieurs masternodes depuis le même serveur ?
Les masternodes sont conçus pour aider le réseau. Par conséquent, ils doivent se trouver sur des serveurs séparés. Essayer d'en lancer plus d'un sur le même serveur peut vous sembler être une bonne idée, mais cela n'aide pas beaucoup le Chaincoin ! Ceci étant dit, nous n'avons pas trouvé de manière pérenne de lancer plusieurs masternodes depuis le même serveur, chacun requérant sa propre adresse IP. Il est possible que cela évolue, avec des changements dans le code. Si cela se produit, nous modifierons le Wiki en conséquence.

## 4. Comment mettre en place un masternode sur Mac/Windows/Raspberry Pi/mon réfrigérateur ?
Nous travaillons avec des membres de l'équipe et des développeurs, afin de créer des guides pour les autres systèmes d'exploitations. Votre masternode ne doit pas être hébergé sur votre ordinateur personnel. Il a besoin d'être sur un réseau très rapide, 24 heures sur 24, 7 jours sur 7, avec une adresse IP fixe. Ceci étant dit, pendant que les guides pour les différents systèmes d'exploitations sont développés, nous vous tiendrons informés ici et sur chaincoin.org.

## 5. De combien de Chaincoin ai-je besoin pour lancer un masternode ?
Pour lancer un masternode, vous aurez besoin d'avoir exactement 1000 Chaincoin (CHC). Ces Chaincoins doivent être transférés en une seule transaction. N'envoyez pas 2 x 500 Chaincoins, car cela ne fonctionnera pas.

## 6. Qu'est-ce que "POS_ERROR" quand je vérifie l'IP de mon masternode ? Que dois-je faire ?
`POS_ERROR` — Arrêtez le service masternode. Effacez `mncache.dat`. Relancez le service masternode. Dévérrouillez le node depuis le wallet, puis reverrouillez-le. - sliff2000

## 7. J'obtiens une erreur "You must set masternode=1 in the configuration file"".
Cette erreur se produit quand vous ne réglez pas "masternode=1" dans le fichier `chaincoin.conf`, ou bien que vous placez `chaincoin.conf` dans le mauvais répertoire. La plupart des problèmes sont causés par des oublis. (point) devant chaincoin quand vous suivez le guide masternode. Dans les systèmes UNIX, `.chaincoin` et `chaincoin` sont deux répertoires différents. Pour vérifier le contenu de chaincoin.conf file, tapez `nano ~/.chaincoin/chaincoin.conf` et ajoutez les lignes manquantes pour résoudre le problème.

## 8. Comment vérifier si mon masternode fonctionne ?   
Vous pouvez vérifier le statut de votre masternode en tapant `masternodelist status <l'IP de votre MN>`. Si le statut est `Enabled`, alors votre Masternode est bien lancé.

## 9. Est-ce qu'avoir plus de Chaincoins sur le masternode augmente la récompense ?
Non, si vous avez plusieurs milliers de Chaincoins, vous pouvez augmenter vos récompenses en lançant plusieurs masternodes.

## 10. Est-il possible de configurer un masternode avec NoIP ou une IP dynamique ?
Oui, c'est possible.

## 11. Si j'ai démarré mon masternode il y a deux jours, et que je n'ai toujours pas reçu de récompenses, est-ce normal ? Que dois-je faire ?
Premièrement, vérifiez le statut de votre masternode, en tapant `masternodelist status <l'IP de votre MN>`. S'il répond `Enabled`, il fonctionne, et vous recevrez votre récompense. S'il dit `Expired`, redémarrez-le. Les récompenses sont aléatoires, par conséquent, cela peut prendre quelques jours avant de recevoir votre première récompense. Parfois vous aurez plusieurs récompenses dans une journée, ensuite vous n'en aurez plus pendant un long moment. Plus il y aura de masternodes, plus cela prendra du temps.

## 12. Où se situe mon wallet.dat ?
Pour le porte monnaie visuel, vous avez spécifié le chemin au premier lancement du logiciel.
Par défaut :
Sur Windows 7 et plus : `C:\Users\<NomDutilisateur>\AppData\Roaming\Chaincoin` en remplaçant `<NomDutilisateur>` par votre nom d'utilisateur.
Sur Ubuntu (et autres Linux) : `~/.chaincoin`
Sur Mac : `~/Library/Application Support/Chaincoin`

## 13. Comment éditer le fichier "chaincoin.conf" sur un VPS Ubuntu ?
Tapez `nano ~/.chaincoin/chaincoin.conf`.

## 14. J'ai envoyé mes Chaincoins depuis Cryptopia vers mon VPS. Cryptopia dit que le transfert est complet, mais j'ai toujours "0 CHC" quand je vérifie le solde avec "chaincoind getinfo". Mes Chaincoins sont-ils perdus ? 
Vos Chaincoins ne sont pas perdus. Pour voir le solde sur le VPS, le wallet qui s'y trouve doit se synchroniser avec le réseau. Une fois ce procédé terminé, vous verrez vos fonds. Pour voir si la transaction est passée dans la blochain, copiez-collez votre adresse de réception dans Blochain Explorer (http://104.238.153.140:3001/). Cela vous montrera le solde de cette adresse.

## 15. Mon wallet ne synchronise pas, j'ai 0 connections depuis des heures. Y a-t'il une solution ?
Vous pouvez résoudre ce problème en ajoutant directement des nodes dans chaincoin.conf, sous la ligne `listen=1`. Il vous faudra ensuite redémarrer le client.
Les listes de nodes peuvent être affichées en tapant `chaincoin-cli masternode list`, puis en les ajoutant si elles sont activées. Alternativement, vous pouvez trouver des nodes sur Block Explorer (http://104.238.153.140:3001/network), mais gardez à l'esprit que certains peuvent être des ordinateurs personnels et donc hors ligne par moment. Si vous êtes vraiment paresseux, copiez quelques nodes de la liste (elle est crée aléatoirement en copiant-collant 40 noeuds de la réponse à `masternodelist` du 16/07/2017)

## 16. Mon node ne répond plus aux commandes. Quand je tape "chaincoind getinfo", rien ne se passe, et je ne peux plus l'éteindre avec "chaincoind stop".
Vous allez devoir tuer le processus et redémarrer le serveur.

## 17. Quand dois-je faire une sauvegarde de mon wallet ?
Il est toujours préférable de sauvegarder votre wallet.dat avant d'envoyer les fonds sur votre wallet. Si vous avez suivi le tutorial, la meilleure chose à faire est before you send the coins to your wallet. Si vous avez suivi le tutorial, le meilleur moment pour la faore est juste après avoir généré une nouvelle adresse avec `chaincoind getaccountaddress 0`. Vous pouvez aussi faire une sauvegarde après la transaction.

## 18. Comment sauvegarder wallet.dat ?
La façon la plus simple est d'utiliser un logiciel comme Filezilla (https://filezilla-project.org/download.php). Pour vous connecter à votre serveur, tapez son adresse IP et le port 22, allez dans le dossier .chaincoin, et téléchargez "wallet.dat".

## 19. Comment résoudre l'erreur "Invalid masternodeprivkey. Please see documentation." ?
Assurez vous d'avoir récupéré le code le plus récent depuis GitHub, car ce bug a été résolu.

## 20. Je n'arrive pas à compiler le code, comment cela se fait ?
Beaucoup de chose peuvent être en erreur. Vous aurez besoin de trouver l'erreur spécifique et de la corriger. Si vous suivez un guide et que vous recontrez une erreur, vous devrez corriger l'erreur avant de continuer, sans quoi le procédé ne sera pas complet.

Voici 5 commandes très simple qui installeront les dépendances nécessaires pour compiler le wallet sans interface graphique (en ligne de commande) sur Ubuntu :   
- `sudo add-apt-repository ppa:bitcoin/bitcoin`
- `sudo apt-get update`
- `sudo apt-get install build-essential libtool autotools-dev autoconf automake`
- `sudo apt-get install pkg-config libssl-dev libdb4.8-dev libdb4.8++-dev`
- `sudo apt-get install libevent-dev libboost-all-dev libminiupnpc-dev`
Après cela, en admettant que vous avez cloné le repository, et êtes dans le bon dossier, vous aurez besoin de passer les 4 commandes suivantes, qui devront toutes se compléter sans erreurs.
- `./autogen.sh`
- `./configure --without-gui --disable-tests`
- `make`
- `sudo make install`
