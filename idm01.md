<h1>Entendimiento y visualización del proceso de instalación</h1>

<p>
<strong>Meta:</strong>
<br>Entender el proceso de instalación de la solución Red Hat Identity Management así como el diseño básico para una correcta implementación.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Implementar Red Hat Identity Management
<br>- Actualizar la instalacion de Red Hat Identity Management
</p>
<p>
<strong>Secciones:</strong>
<br>-  .(Teórico - Practico)
<br>- Particionamient, formateo y montaje persisten de particiones swap.(Teórico - Practico)
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Caso practico de instalacion de Red IDM</strong>

El proceso de instalación inicia con la habilitación de los repositorios de sistema operativo `rhel-8-for-x86_64-baseos-rpms` y `rhel-8-for-x86_64-appstream-rpms` con los comandos:

`# subscription-manager repos --enable=rhel-8-for-x86_64-baseos-rpms`

`# subscription-manager repos --enable=rhel-8-for-x86_64-appstream-rpms`


En caso de no contar con una suscripción activa, se puede utilizar un repositorio creado a partir del ISO de RHEL 8.2 editando el archivo de configuración de repositorio en la ruta `/etc/yum.repos.d/rhel.repo` con el siguiente contenido:
```text
bootstrap/
â””â”€â”€ dist/
    â”œâ”€â”€ css/
    â”‚   â”œâ”€â”€ bootstrap-grid.css
    â”‚   â”œâ”€â”€ bootstrap-grid.css.map
    â”‚   â”œâ”€â”€ bootstrap-grid.min.css
    â”‚   â”œâ”€â”€ bootstrap-grid.min.css.map
    â”‚   â”œâ”€â”€ bootstrap-reboot.css
    â”‚   â”œâ”€â”€ bootstrap-reboot.css.map
    â”‚   â”œâ”€â”€ bootstrap-reboot.min.css
    â”‚   â”œâ”€â”€ bootstrap-reboot.min.css.map
    â”‚   â”œâ”€â”€ bootstrap-utilities.css
    â”‚   â”œâ”€â”€ bootstrap-utilities.css.map
    â”‚   â”œâ”€â”€ bootstrap-utilities.min.css
    â”‚   â”œâ”€â”€ bootstrap-utilities.min.css.map
    â”‚   â”œâ”€â”€ bootstrap.css
    â”‚   â”œâ”€â”€ bootstrap.css.map
    â”‚   â”œâ”€â”€ bootstrap.min.css
    â”‚   â””â”€â”€ bootstrap.min.css.map
    â””â”€â”€ js/
        â”œâ”€â”€ bootstrap.bundle.js
        â”œâ”€â”€ bootstrap.bundle.js.map
        â”œâ”€â”€ bootstrap.bundle.min.js
        â”œâ”€â”€ bootstrap.bundle.min.js.map
        â”œâ”€â”€ bootstrap.esm.js
        â”œâ”€â”€ bootstrap.esm.js.map
        â”œâ”€â”€ bootstrap.esm.min.js
        â”œâ”€â”€ bootstrap.esm.min.js.map
        â”œâ”€â”€ bootstrap.js
        â”œâ”€â”€ bootstrap.js.map
        â”œâ”€â”€ bootstrap.min.js
        â””â”€â”€ bootstrap.min.js.map
```


<br>`[BaseOS]`
<br>`name=BaseOS`
<br>`enabled=1`
<br>`baseurl=<ruta de la ISO montada>/BaseOS`
<br>`gpgcheck=1`
<br>`gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release`
<br>`###`
<br>`[AppStream]`
<br>`name=AppStream`
<br>`enabled=1`
<br>`baseurl=<ruta de la ISO montada>/AppStream`
<br>`gpgcheck=1`
<br>`gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release`

El comando `yum repolist` nos permitirá validar la disponibilidad de los repositorios ya sean por suscripción o por ISO

`# yum repolist`

Al validar la disponibilidad de los repositorios se podrá activar el módulo de IDM con:

`# yum module enable idm:DL1`

`# yum distro-sync`

Finalmente, el proceso de instalación se podrá iniciar con el comando:

`yum module install idm:DL1/server`

Considerar que el proceso de instalación puede realizarse con diferentes módulos además del servidor base, también existen otros módulos:
<br>- server
<br>- dns
<br>- adtrust
<br>- client


</p>