# DockerLabs · BorazuwarahCTF

La página del reto mostraba una imagen cuyos metadatos revelaban el nombre de una cuenta. La cuenta tenía una contraseña débil y permisos amplios de sudo. El recorrido terminó con una sesión verificada como root.

## 1. Despliegue y conectividad

Desde la carpeta con el paquete del reto y el script de DockerLabs inicié el contenedor.

```bash
sudo bash auto_deploy.sh borazuwarahctf.tar
```

![Despliegue del contenedor y dirección IP asignada](capturas/01-despliegue.png)

En otra terminal comprobé la conectividad. Si el despliegue asigna otra IP, sustituye la del ejemplo.

```bash
ping -c 4 172.17.0.2
```

Recibí cuatro respuestas y la salida indicó un 0 % de pérdida.

![Comprobación de conectividad mediante ping](capturas/02-conectividad.png)

## 2. Reconocimiento de servicios

Usé Nmap para revisar todos los puertos TCP (`-p-`), detectar versiones (`-sV`) y ejecutar los scripts predeterminados (`-sC`). Guardé la salida con `-oN escaneo`.

```bash
nmap -sVC -p- 172.17.0.2 -oN escaneo
```

| Puerto | Servicio | Versión detectada |
| --- | --- | --- |
| 22/tcp | SSH | OpenSSH 9.2p1 Debian 2+deb12u2 |
| 80/tcp | HTTP | Apache httpd 2.4.59 (Debian) |

![Escaneo con SSH y HTTP abiertos](capturas/03-servicios.png)

## 3. Pista en los metadatos de la imagen

La página mostraba una imagen. En el inspector del navegador vi que la etiqueta HTML cargaba `imagen.jpeg`. Guardé ese archivo y revisé sus metadatos con ExifTool.

![Página web e inspector con el nombre del archivo](capturas/04-imagen-web.png)

```bash
exiftool imagen.jpeg
```

El campo `Description` mostraba `User: borazuwarah`. El campo `Title` contenía la etiqueta `Password:` seguida de un espacio reservado, sin un valor utilizable. La imagen aportó el nombre de la cuenta.

![Metadatos de imagen.jpeg con el nombre de usuario](capturas/05-metadatos.png)

## 4. Acceso inicial por SSH

La prueba de contraseñas con Hydra encontró una coincidencia. El inicio de sesión por SSH confirmó que correspondía a la cuenta `borazuwarah`. Dentro de la sesión comprobé la identidad y revisé sus permisos.

```bash
whoami
id
sudo -l
```

`whoami` devolvió `borazuwarah`. La salida de `id` confirmó el UID 1000 y la pertenencia al grupo `sudo`.

## 5. Permisos de sudo y confirmación de root

La salida de `sudo -l` mostraba autorización general para ejecutar comandos con privilegios elevados y una regla específica que permitía ejecutar Bash sin contraseña. La operación registrada para cambiar a root usó la autorización general y sí solicitó la contraseña de la cuenta.

En la sesión resultante, `whoami` devolvió `root` e `id` devolvió `uid=0(root) gid=0(root) groups=0(root)`.

![Verificación de identidad y privilegios en la sesión final](capturas/06-identidad-root.png)

## Mitigaciones

- Revisar y eliminar los metadatos innecesarios de las imágenes antes de publicarlas.
- Rotar las contraseñas débiles, preferir claves SSH y desactivar la autenticación por contraseña cuando sea viable.
- Limitar las autorizaciones de sudo a tareas concretas y retirar los permisos que permiten abrir una shell con privilegios elevados.
