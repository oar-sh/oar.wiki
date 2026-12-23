<!-- Generated from the oar.sh docs. Changes made here are overwritten. -->

🌐 [English](https://github.com/oar-sh/oar/wiki/Remote-access-and-security) · [Deutsch](https://github.com/oar-sh/oar/wiki/Fernzugriff-und-Sicherheit-%28DE%29) · **Español** · [Français](https://github.com/oar-sh/oar/wiki/Acc%C3%A8s-%C3%A0-distance-et-s%C3%A9curit%C3%A9-%28FR%29) · [日本語](https://github.com/oar-sh/oar/wiki/%E3%83%AA%E3%83%A2%E3%83%BC%E3%83%88%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E3%81%A8%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3-%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29) · [简体中文](https://github.com/oar-sh/oar/wiki/%E8%BF%9C%E7%A8%8B%E8%AE%BF%E9%97%AE%E4%B8%8E%E5%AE%89%E5%85%A8-%28%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%29) · [繁體中文](https://github.com/oar-sh/oar/wiki/%E9%81%A0%E7%AB%AF%E5%AD%98%E5%8F%96%E8%88%87%E5%AE%89%E5%85%A8%E6%80%A7-%28%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87%29)

---

El relay escucha en la máquina en la que se ejecuta. Para usarlo desde un
teléfono cuando estás fuera, algo tiene que llevar la conexión hasta allí. Estas
páginas explican cómo inicias sesión, las formas de hacer accesible el relay y
qué expone eso.

<kbd>Nuevo en 0.9.27</kbd> Cuando tu teléfono ya llega al relay, inicia sesión en él sin
escribir el token del relay: **Settings → Security → Sign in another device**
(Ajustes → Seguridad → Iniciar sesión en otro dispositivo), en un navegador con
la sesión iniciada, crea un enlace que funciona una vez, durante 10 minutos, con
un código QR, y `oar url --sign-in` imprime uno en una terminal del host del
relay. Consulta [Iniciar sesión en otro dispositivo](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29#another-device).
Qué puede hacer cada uno una vez dentro está en [Seguridad](https://github.com/oar-sh/oar/wiki/Seguridad-%28ES%29).

Los [relays emparejados](https://github.com/oar-sh/oar/wiki/Relays-remotos-y-emparejamiento-%28ES%29) se conectan
entre sí en la **Public address** (Dirección pública) que cada uno tiene en
**Settings → Relays** (Ajustes → Relays): fíjala en la dirección pública del
túnel o del proxy en ambos relays antes de emparejarlos. Si esa dirección
cambia, las claves de un relay emparejado con clave quedan retenidas hasta que
confirmes la nueva en **Settings → Relays** y luego pulses **Re-pair** (Volver a
emparejar).

- **[Acceso e inicio de sesión](https://github.com/oar-sh/oar/wiki/El-token-del-relay-y-qui%C3%A9n-llega-al-relay-%28ES%29)**: Cómo decide el relay quién entra — el token del relay, la cookie de inicio de sesión, la rotación del token, solo esta máquina frente a LAN y qué está abierto sin token.
- **[Túnel SSH](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-t%C3%BAnel-SSH-%28ES%29)**: Deja que el relay abra un túnel SSH inverso hacia un servidor que controlas, para llegar a él desde cualquier sitio sin abrir un puerto en casa.
- **[Cloudflare Tunnel](https://github.com/oar-sh/oar/wiki/Llegar-al-relay-por-un-Cloudflare-Tunnel-%28ES%29)**: Dale al relay una dirección HTTPS pública sin un servidor propio: el relay ejecuta cloudflared de Cloudflare por ti. Configuración, comportamiento y solución de problemas.
- **[Proxy inverso](https://github.com/oar-sh/oar/wiki/Ejecutar-el-relay-detr%C3%A1s-de-un-proxy-inverso-%28ES%29)**: Pon Caddy, nginx o el edge de un túnel delante del relay de OAR — qué debe dejar pasar el proxy, las claves de configuración para un proxy en otro host (trustProxy, allowedOrigins, localhostOnly) y qué endpoints solo responden a la propia máquina del relay.
- **[Resumen de seguridad](https://github.com/oar-sh/oar/wiki/Qu%C3%A9-expone-OAR-y-qu%C3%A9-no-%28ES%29)**: Una página para el propietario que pone un relay en internet — el modelo de confianza, qué es público, a qué llega un navegador con sesión iniciada, dónde se guardan los secretos y qué sale de la máquina.

---

<sub>Esta página es una copia de <a href="https://oar.sh/es/docs/remote-access/">oar.sh/es/docs/remote-access/</a>. Los cambios hechos aquí se sobrescriben.</sub>
