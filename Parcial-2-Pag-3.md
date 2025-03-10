# Clase 10/03/2025
***
## Protocolo SSH y *Port Forwarding*
![image](https://github.com/user-attachments/assets/ad119df9-8b9e-478a-bcc3-8f07f0633c46)

En otras palabras, le pides al servidor crear un *listener* con la dirección *localhost* en cierto puerto con el fin de que el servidor te ofrezca un servicio.

`ssh -L localhost:8000:remote:80`

Lo mismo se puede hacer pero ahora el listener se crea en el servidor para que la máquina cliente pueda ofrecer un servicio al servidor.

`ssh -R 0.0.0.0:8080:server:80`

## Aviso: Dockerfile con SNORT ya disponible.
## UTM: Gestor unificada de Amenazas
Se trata de una distribuicion de seguridad que contiene firewall, antivirus, antispyware, entre otros servicios de seguridad. Muchas distribuiciones son miy pesadas y ocupan muchos recursos, pero ClearOS es una distro de Linux de UTM Open source. 