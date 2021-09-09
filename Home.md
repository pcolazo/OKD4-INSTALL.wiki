Welcome to the OKD4-INSTALL wiki!

== '''Install OKD 4.5''' ==

''Infraestructura 1 bootstrap, 3 control plane, 3 compute y 1 balanceador''

Nombre del cluster: '''okd.example.com'''

=== Requerimientos previos: ===

- 8 ips
- Registro DNS:

* *.okd.example.com (WILDCARD)
* api.okd.example.com
* api-int.okd.example.com

=== claves privadas usuario '''core''' ===

==== Creacion de usuario core ====

<pre>
adduser core
</pre>

==== Creacion de clave privada ====
<pre>
su  - core
ssh-keygen -t rsa -b 4096 -N '' -f ~/.ssh/id_rsa
</pre>
==== Iniciar ssh-agent como una tarea en segundo plano ====
<pre>
eval "$(ssh-agent -s)"
</pre>

==== Agregar clave privada al ssh-agent ====
<pre>
ssh-add ~/.ssh/id_rsa
</pre>
Esta clave debe ser proporcionado al instalar okd

Descarga del archivo de instalación y cliente oc en una maquina local

https://github.com/openshift/okd/releases
Los archivos se deben conservar luego de la instalación
<pre>
tar xvf openshift-client-linux.tar.gz
tar xvf openshift-install-linux.tar.gz
#mover instalador a /usr/local/bin
</pre>
Descargar pull secret: https://cloud.redhat.com/openshift/install/pull-secret (se requiere login)<br />
Es necesario para autenticarse con los servicios que descarga para los componentes de okd<br />
Se puede usar un pull-secret de RedHat o el valor predeterminado de '{"auths": {"fake": {"auth":"bar"}}}' como pull-secret .<br />

=== Archivo de configuración para instalación ===
<pre>
cd ~/
git clone URL
cd okd4_install
'''Editar install-config.yaml y configurar PROXY (SI USA), SUBNET, EXCEPCIONES DE PROXY, SSH_KEY, PULLSECRET, ETC'''

'''Hacer un backup del archivo install-config.yaml'''
cp install-config.yaml ~/.
</pre>

=== Generar manifiestos para el cluster ===
<pre>
openshift-install create manifests --dir=~/okd4_install/
</pre>
=== Hacer un backup de este archivo ===

Eliminar los archivos de manifiesto de Kubernetes que definen las máquinas del plano de control y calculan machineSets:
rm -f openshift/99_openshift-cluster-api_master-machines-*.yaml openshift/99_openshift-cluster-api_worker-machineset-*.yaml

=== Crear archivos de configuración de Ignition ===
<pre>
openshift-install create ignition-configs --dir=~/okd4_install/
</pre>

=== Publicación de los archivos de Ignition ===

Crear un servidor httpd en la maquina usada para la instalación publicando la carpeta de instalación:
okd4_install/ (crear link simbolico o crear la carpeta directamente en /var/www/html con permiosos apache y 755)
Deben poder acceder todos los nodos

APACHE HOST para instalacion balancer.example.com:
<pre>
dnf install -y httpd
#Change httpd to listen port to 8080:
sed -i 's/Listen 80/Listen 8080/' /etc/httpd/conf/httpd.conf
#Enable and Start httpd service/Allow port 8080 on the firewall:
setsebool -P httpd_read_user_content 1
systemctl enable httpd
systemctl start httpd
firewall-cmd --permanent --add-port=8080/tcp
firewall-cmd --reload
cp -r -p ~/okd4_install /var/www/html/.
</pre>

==== AGREGAR DIAGRAMA DE INFRAESTRUCTURA ====


==== imagen ISO ====

Luego de crear las VMs cargar la imagen ISO de Fedora coreOS

==== Configuracion e instalación del SO ====
Luego de iniciado el sistema operativo en modo live se debe configurar HOSTNAME y RED en cada VM y lanzar la instalacion del SO tomando la configuracion generada para OKD dentro del directorio okd4_install

== Configurar la red: ==
<pre>
sudo nmtui
nombre de la red: $NETDEV
Completar datos de red. El IP debe ir con el prefix /24
</pre>
== Ejecutar la instalación: ==

Editar la url con boostrap.ign/worker.ign/master.ign segun corresponda
<pre>
sudo coreos-installer install /dev/$DEVISE --ignition-url http://$APACHERHOST:8080/okd4_install/master.ign --copy-network --insecure-ignition
sudo coreos-installer install /dev/$DEVISE --ignition-url http://$APACHERHOST:8080/okd4_install/worker.ign --copy-network --insecure-ignition
</pre>

==== Configurar e instalar HAPROXY en las maquinas de lb ====
<pre>
dnf install haproxy -y
selinux: setsebool -P haproxy_connect_any 1
systemctl enable haproxy
systemctl start haproxy
systemctl status haproxy

firewall-cmd --permanent --add-port=6443/tcp
firewall-cmd --permanent --add-port=22623/tcp
firewall-cmd --permanent --add-service=http
firewall-cmd --permanent --add-service=https
firewall-cmd --reload
</pre>
Ejemplo de configuración: https://github.com/cragr/okd4_files/blob/master/haproxy.cfg (cambiar nombres e ips)
Reiniciar servicio de haproxy
<pre>
systemctl restart haproxy
</pre>

=== Creando Cluster ===
Se debe haber completado el proceso de arranque de todas las maquinas antes de crear el cluster
<pre>
openshift-install --dir=~/okd4_install wait-for bootstrap-complete \
--log-level=info
Posible log info: warn, debug, error, info
</pre>

