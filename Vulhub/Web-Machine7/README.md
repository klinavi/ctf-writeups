## Writeup

## Resumen ejecutivo

La máquina expone un único servicio HTTP (puerto 80, Apache 2.4.46 sobre Debian) que aloja una aplicación web de "login de red". El vector de acceso inicial surge de un archivo `exploit.html` expuesto, que contiene un formulario auto-enviado por `POST` hacia `/profile.php`; al recrear ese formulario apuntando hacia la IP de la máquina víctima y capturar la respuesta con un servidor PHP propio, se obtiene una flag parcial. La enumeración posterior (asistida por un writeup externo, dado que gobuster no lograba descubrirlo) revela el directorio oculto `/enter_network`, protegido por dos cookies que aparentan ser legítimas pero en realidad son cadenas codificadas en URL-encode y Base64: una contiene un hash Argon2i del usuario y la otra un hash MD5 del rol, que al crackearse revela el valor `admin`. A partir de aquí se plantean dos soluciones: la primera consiste en modificar manualmente la cookie de rol al valor correspondiente a `admin` para acceder a `admin.php` y obtener la segunda parte de la flag; la segunda utiliza `sqlmap` sobre la petición `POST` capturada hacia `/enter_network/index.php` para identificar una inyección SQL, enumerar las bases de datos (destacando una llamada `Machine`, añadida manualmente), sus tablas y finalmente sus columnas/filas, de donde se extrae la flag. La nota no documenta una fase de escalada de privilegios a nivel de sistema operativo, sino que se centra en la obtención de flags mediante la explotación web. La dificultad **Media** asignada se justifica por la necesidad de interpretar y adaptar el comportamiento del `exploit.html`, identificar cookies ofuscadas que no son evidentes a simple vista, y aplicar tanto manipulación manual de cookies como inyección SQL para completar el reto.

| Creador | Nombre de la máquina | Dificultad | Plataforma |
| --- | --- | --- | --- |
| Duty Mastr | Web-machine7 | Media | VulnHub |

### Hosts discovery (descubrimiento de hosts)

![](imagenes/1.png)

### Enumeración

```bash
# Nmap 7.98 scan initiated Sun Mar 29 08:19:20 2026 as: /usr/lib/nmap/nmap -p- -sCV -sS -Pn --min-rate 5000 -vvv -oX nmap.xml -oN nmap.txt 192.168.0.124
Nmap scan report for kali (192.168.0.124)
Host is up, received arp-response (0.00016s latency).
Scanned at 2026-03-29 08:19:20 -03 for 8s
Not shown: 65534 closed tcp ports (reset)
PORT   STATE SERVICE REASON         VERSION
80/tcp open  http    syn-ack ttl 64 Apache httpd 2.4.46 ((Debian))
|_http-title: Site doesn't have a title (text/html).
| http-methods: 
|_  Supported Methods: GET POST OPTIONS HEAD
|_http-server-header: Apache/2.4.46 (Debian)
MAC Address: 08:00:27:ED:BD:C7 (Oracle VirtualBox virtual NIC)

Read data files from: /usr/share/nmap
Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
# Nmap done at Sun Mar 29 08:19:28 2026 -- 1 IP address (1 host up) scanned in 7.70 seconds

```

| Vector | Servicio (Puerto) | Estado  | Qué permite                          | Qué intentar | Notas |
| ------ | ----------------- | ------- | ------------------------------------- | ------------ | ----- |
| 1      | http (80)         | Abierto | Gran abanico de vulnerabilidades web  |              |       |

# Solución 1

![](imagenes/2.png)

El exploit.html se ve interesante

![](imagenes/3.png)

Esto es lo que muestra de primera

![](imagenes/4.png)

Código fuente:

![](imagenes/5.png)

Esto básicamente está hecho para que el navegador envíe una petición por POST hacia localhost/profile.php, no hacia el localhost de la víctima sino al nuestro; es por eso que, siguiendo la lógica, decidí recrear la misma función pero para enviar una petición hacia la máquina víctima

En este caso copié el mismo formulario, solo cambiando la IP destino; levanté un servidor con PHP y subí un archivo para ver la respuesta

![](imagenes/6.png)

Haciendo eso pude conseguir una flag parcial

![](imagenes/7.png)

Después de enumerar e intentar muchas cosas, recurrí a un writeup el cual decía que había un directorio `/enter_network`; igualmente intenté enumerar con gobuster a ver si lo encontraba, pero después de probar muchas wordlists me di cuenta de que varias personas que resolvieron la máquina tampoco pudieron encontrarla sin ayuda de la documentación

![](imagenes/8.png)

Aquí está la parte clave: la primera forma está en poner atención a las cookies en la petición; con Burp Suite es más fácil darse cuenta de que, aparentando ser cookies legítimas, en verdad solo es texto codificado en URL-encode y Base64

```php
user=JGFyZ29uMmkkdj0xOSRtPTY1NTM2LHQ9NCxwPTEkYWxoMWVUaEpPV3RKUzJ3dVl6Vm5jZyRGQXFXbmowWlh0eDA3MFJOcFkvMWxKMmUzajNxUnJYb2xNZTZFWFQvMEkw; 
// Esta primera cookie se veria algo asi 
// $argon2i$v=19$m=65536,t=4,p=1$MXhhcTVXOVNsRGZxNDdYUA$O Ph3Si3V1dUKzLNZtjZxpknZovRWeKyWsiSlQTOnV8

role=MjEyMzJmMjk3YTU3YTVhNzQzODk0YTBlNGE4MDFmYzM%253D
// Esta segunda cookie de rol nos termina dando un hash en md5 el cual crackeado es admin
// 21232f297a57a5a743894a0e4a801fc3

```

![](imagenes/9.png)

Ya con esto solo queda modificar la cookie de rol al momento de hacer la petición a admin.php y poner admin para conseguir la otra parte de la cookie que conseguimos previamente

![](imagenes/10.png)

# Solución 2

La segunda forma es usar `sqlmap`, para que busque vulnerabilidades (SQLI) SQL Injection

Solo es pasarle la petición capturada con Burp Suite

```
POST /enter_network/index.php HTTP/1.1
Host: 192.168.0.124
User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:140.0) Gecko/20100101 Firefox/140.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate, br
Content-Type: application/x-www-form-urlencoded
Content-Length: 32
Origin: http://192.168.0.124
Connection: keep-alive
Referer: http://192.168.0.124/enter_network/index.php
Cookie: user=JGFyZ29uMmkkdj0xOSRtPTY1NTM2LHQ9NCxwPTEkYWxoMWVUaEpPV3RKUzJ3dVl6Vm5jZyRGQXFXbmowWlh0eDA3MFJOcFkvMWxKMmUzajNxUnJYb2xNZTZFWFQvMEkw; role=MjEyMzJmMjk3YTU3YTVhNzQzODk0YTBlNGE4MDFmYzM%253D
Upgrade-Insecure-Requests: 1
Priority: u=0, i

user=argon2i&pass=admin&sub=SEND
```

![](imagenes/11.png)

Conseguí los nombres de las bases de datos

La base de datos Machine llama la atención ya que seguramente fue añadida manualmente

![](imagenes/12.png)

Enumeré las tablas dentro de la base de datos Machine

![](imagenes/13.png)

Finalmente enumeré las columnas y filas, consiguiendo la flag

![](imagenes/14.png)
