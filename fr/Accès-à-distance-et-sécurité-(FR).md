<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Remote-access-and-security) · [Deutsch](https://github.com/oar-sh/oar/wiki/Fernzugriff-und-Sicherheit-%28DE%29) · [Español](https://github.com/oar-sh/oar/wiki/Acceso-remoto-y-seguridad-%28ES%29) · **Français** · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E3%81%A8%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E4%B8%8E%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E5%AD%98%E5%8F%96%E8%88%87%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

Le relais écoute sur la machine où il tourne. Pour l’utiliser depuis un téléphone
en déplacement, il faut que quelque chose y achemine la connexion. Ces pages
expliquent comment vous vous connectez, les façons de rendre le relais joignable
et ce que cela expose.

<kbd>Ajouté en 0.9.27</kbd> Une fois que votre téléphone joint le relais, connectez-le sans taper
le token du relais : **Settings → Security → Sign in another device** (Réglages → Sécurité → Connecter un autre appareil), sur un navigateur
déjà connecté, crée un lien valable une fois, pendant 10 minutes, avec un QR
code, et `oar url --sign-in` en affiche un dans un terminal sur l’hôte du relais. Voir
[Connecter un autre appareil](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29#another-device). Qui peut faire quoi
une fois connecté est décrit dans [Sécurité](https://github.com/oar-sh/oar/wiki/S%C3%A9curit%C3%A9-%28FR%29).

Les [relais associés](https://github.com/oar-sh/oar/wiki/Relais-distants-et-association-%28FR%29) se joignent à
l’**Public address** (Adresse publique) que chacun a dans **Settings → Relays** (Réglages → Relais) : réglez-la sur
l’adresse publique du tunnel ou du proxy, sur les deux relais, avant de les associer. Quand cette
adresse change, les clés d’un relais à clé sont retenues jusqu’à ce que vous confirmiez la nouvelle
dans **Settings → Relays**, puis **Re-pair** (Réassocier).

- **[Accès et connexion](https://github.com/oar-sh/oar/wiki/Le-token-du-relais-et-qui-peut-joindre-le-relais-%28FR%29)**: Comment le relais décide qui entre — le token du relais, le cookie de connexion, le renouvellement du token, cette machine uniquement ou LAN, et ce qui est ouvert sans token.
- **[Tunnel SSH](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-tunnel-SSH-%28FR%29)**: Laisser le relais ouvrir un tunnel SSH inverse vers un serveur que vous contrôlez, pour le joindre de partout sans ouvrir de port chez vous.
- **[Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Joindre-le-relais-par-un-Cloudflare-Tunnel-%28FR%29)**: Donner au relais une adresse HTTPS publique sans serveur à vous. Le relais fait tourner cloudflared de Cloudflare pour vous. Mise en place, comportement et dépannage.
- **[Proxy inverse](https://github.com/oar-sh/oar/wiki/Faire-tourner-le-relais-derri%C3%A8re-un-proxy-inverse-%28FR%29)**: Placer Caddy, nginx ou la périphérie d’un tunnel devant le relais OAR — ce que le proxy doit laisser passer, les clés de config pour un proxy sur un autre hôte (trustProxy, allowedOrigins, localhostOnly) et les points d’accès qui ne répondent qu’à la machine même du relais.
- **[Vue d’ensemble de la sécurité](https://github.com/oar-sh/oar/wiki/Ce-qu%E2%80%99OAR-expose%2C-et-ce-qu%E2%80%99il-n%E2%80%99expose-pas-%28FR%29)**: Une seule page pour le propriétaire qui met un relais sur internet — le modèle de confiance, ce qui est public, ce qu’atteint un navigateur connecté, où vivent les secrets, ce qui quitte la machine.

---

<sub>Cette page est une copie de <a href="https://oar.sh/fr/docs/remote-access/">oar.sh/fr/docs/remote-access/</a>. Les modifications faites ici sont écrasées.</sub>
