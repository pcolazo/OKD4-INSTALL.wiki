Welcome to the OKD4-INSTALL wiki!

# Install OKD 4.5

Infraestructura 1 bootstrap, 3 control plane, 3 compute y 1 balanceador

Nombre del cluster: okd.example.com

# Requerimientos previos:
> ```
> - 8 ips
> - Registro DNS:
> - *.okd.example.com (WILDCARD)
> - api.okd.example.com
> - api-int.okd.example.com
> ```

# claves privadas usuario core

# Creacion de usuario core

<pre>
adduser core
</pre>

# Creacion de clave privada
<pre>
su  - core
ssh-keygen -t rsa -b 4096 -N '' -f ~/.ssh/id_rsa
</pre>
# Iniciar ssh-agent como una tarea en segundo plano
<pre>
eval "$(ssh-agent -s)"
</pre>

# Agregar clave privada al ssh-agent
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

# Archivo de configuración para instalación
<pre>
cd ~/
git clone URL
cd okd4_install
Editar install-config.yaml y configurar PROXY (SI USA), SUBNET, EXCEPCIONES DE PROXY, SSH_KEY, PULLSECRET, ETC

Hacer un backup del archivo install-config.yaml
cp install-config.yaml ~/.
</pre>

# Generar manifiestos para el cluster
<pre>
openshift-install create manifests --dir=~/okd4_install/
</pre>

# Hacer un backup de este archivo

Eliminar los archivos de manifiesto de Kubernetes que definen las máquinas del plano de control y calculan machineSets:
rm -f openshift/99_openshift-cluster-api_master-machines-*.yaml openshift/99_openshift-cluster-api_worker-machineset-*.yaml

# Crear archivos de configuración de Ignition
<pre>
openshift-install create ignition-configs --dir=~/okd4_install/
</pre>

# Publicación de los archivos de Ignition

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

# AGREGAR DIAGRAMA DE INFRAESTRUCTURA


# imagen ISO

Luego de crear las VMs cargar la imagen ISO de Fedora coreOS

# Configuracion e instalación del SO
Luego de iniciado el sistema operativo en modo live se debe configurar HOSTNAME y RED en cada VM y lanzar la instalacion del SO tomando la configuracion generada para OKD dentro del directorio okd4_install

# Configurar la red:
<pre>
sudo nmtui
nombre de la red: $NETDEV
Completar datos de red. El IP debe ir con el prefix /24
</pre>

# Ejecutar la instalación:
Editar la url con boostrap.ign/worker.ign/master.ign segun corresponda
<pre>
sudo coreos-installer install /dev/$DEVISE --ignition-url http://$APACHERHOST:8080/okd4_install/master.ign --copy-network --insecure-ignition
sudo coreos-installer install /dev/$DEVISE --ignition-url http://$APACHERHOST:8080/okd4_install/worker.ign --copy-network --insecure-ignition
</pre>

# Configurar e instalar HAPROXY en las maquinas de lb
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

# Creando Cluster
Se debe haber completado el proceso de arranque de todas las maquinas antes de crear el cluster
<pre>
openshift-install --dir=~/okd4_install wait-for bootstrap-complete --log-level=info
Posible log info: warn, debug, error, info
</pre>

# El comando tiene éxito cuando el servidor de la API de Kubernetes indica que se ha iniciado en las máquinas del plano de control.
Una vez finalizado el proceso de arranque, elimine la máquina bootstrap del balanceador y apagar el bootstrap (luego se puede eliminar).

# En caso de falla
Se pueden descargar los logs del boostrap y master de la siguiente manera:
<pre>
./openshift-install gather bootstrap --bootstrap $BOOTSTRAPHOST --master $CTLHOST1 --master $CTLHOST2 --master $CTLHOSTN
</pre>

# Iniciar sesión en el clúster
Exporta las kubeadmin credenciales:
<pre>
export KUBECONFIG=okd4_install/auth/kubeconfig
echo "KUBECONFIG=/home/core/okd4_install/auth/kubeconfig" >> /etc/environment
</pre>

# Verifique que pueda ejecutar oc comandos con éxito utilizando la configuración exportada:
<pre>
oc whoami
system:admin
</pre>

# Confirme que el clúster reconoce las máquinas:
<pre>
oc get nodes
</pre>

# Revise las solicitudes de firma de certificados (CSR) pendientes y asegúrese de ver una solicitud de cliente y servidor con Pending o el Approved estado de cada máquina que agregó al clúster
<pre>
oc get csr
</pre>

# Si las CSR no fueron aprobadas, después de que todas las CSR pendientes para las máquinas que agregó estén en Pending estado, apruebe las CSR para sus máquinas de clúster:
# Para aprobar individualmente:
<pre>
oc adm certificate approve <csr_name>
</pre>

# Para aprobar todas las pendientes:
<pre>
oc get csr -o go-template='{{range .items}}{{if not .status}}{{.metadata.name}}{{"\n"}}{{end}}{{end}}' | xargs oc adm certificate approve
</pre>

# Configuración inicial del operador
Una vez que se inicializa el plano de control, debe configurar inmediatamente algunos operadores para que todos estén disponibles.
<pre>
watch -n5 oc get clusteroperators
</pre>

# Configure los operadores que no están disponibles.

Registro de imágenes eliminado durante la instalación
En plataformas que no proporcionan almacenamiento de objetos compartibles, el Operador de registro de imágenes de OpenShift se inicia a sí mismo como Removed. Esto permite openshift-installer completar instalaciones en estos tipos de plataformas.

Después de la instalación, debe editar la configuración del Operador de registro de imágenes para cambiar ManagementStatede Removeda Managed.

La consola Prometheus proporciona una ImageRegistryRemoved alerta, por ejemplo:
"Imagen registro se ha eliminado. ImageStreamTags, BuildConfigsY DeploymentConfigsque se hace referencia ImageStreamTagspuede no funcionar como se espera. Por favor, configure el almacenamiento y actualizar la configuración de Managed estado editando configs.imageregistry.operator.openshift.io."

# Configuración de almacenamiento de registro de imágenes
El image-registry operador no está disponible inicialmente para plataformas que no proporcionan almacenamiento predeterminado. Después de la instalación, debe configurar su registro para usar el almacenamiento de modo que el Operador de registro esté disponible.

Para configurar el almacenamiento del registro de imágenes como un tipo de almacenamiento en bloque, parche el registro para que utilice la Recreateestrategia de implementación y se ejecute solo con una 1réplica:
<pre>
oc patch config.imageregistry.operator.openshift.io/cluster --type=merge -p '{"spec":{"rolloutStrategy":"Recreate","replicas":1}}'
</pre>

Completar la instalación en la infraestructura proporcionada por el usuario

# Confirme que todos los componentes del clúster estén en línea:
<pre>
watch -n5 oc get clusteroperators
</pre>
Cuando todos los operadores del clúster lo estén AVAILABLE, puede completar la instalación.

# Supervisar la finalización del clúster
<pre>
openshift-install –dir=okd4_install wait-for install-complete
</pre>

Los archivos de configuración de Ignition que genera el programa de instalación contienen certificados que caducan después de 24 horas. Debe mantener el clúster en funcionamiento durante 24 horas en un estado no degradado para asegurarse de que haya finalizado la primera rotación de certificados.

# Confirme que el servidor de la API de Kubernetes se esté comunicando con los pods.
<pre>
oc get pods --all-namespaces
</pre>
# Vea los registros de un pod que se enumera en el resultado del comando anterior
<pre>
oc logs <pod_name> -n <namespace>
</pre>
Especifique el nombre y el espacio de nombres del Pod, como se muestra en el resultado del comando anterior.

# Inicio de sesion en la UI #
cat okd4_install/auth/kubeadmin-passwsord

# En caso de que falla del openshift-sambles ejecutar:
<pre>
oc import-image
oc delete configs.samples cluster
</pre>
Fuente: https://access.redhat.com/solutions/4563171

# Seteo de time zone
En cada nodo ejecutar
<pre>
sudo rm -rf /etc/localtime ; sudo timedatectl set-timezone America/Argentina/Buenos_Aires
</pre>

# Agregar la registry de nexus como insegura
Para poder agregar la registry privada de nexus debemos ejecutar el siguiente comando: openshift-image-registry
<pre>
oc edit image.config.openshift.io/cluster
</pre>
Debajo de spec: se debe agregar las siguientes lineas:
<pre>
spec:
  registrySources:
    insecureRegistries:
    - $NEXUS-HOST:$PORT
</pre>
Al hacerlo se iran reiniciando los nodos del cluster y se escribira este cambio en el archivo /etc/containers/registries.conf


# Registro para images de redhat
edit secret "pull-secret" registry.redhat.io con usuario $USUARIO y token de password<br />
https://access.redhat.com/terms-based-registry/#/token/$USUARIO<br />
user $USUARIO<br />
password:

registry: registry.okd.example.com<br />
User: indiferente<br />
password: token service account project example-registry<br />

registry: docker.io
user: $USUARIO
password: token creado en docker.io

# Escalado de nodes

- Realizar una instalación normal de coreOS<br />
para que aparezcan los csr editar la config de no_proxy, agregando la ip y el dns<br />
<pre>
oc edit proxy/cluster
</pre>
Aprobar csr (puede demorar en aparecer ya que esta editando en todos los nodos la config del proxy)
<pre>
oc get csr
oc get csr -o go-template='{{range .items}}{{if not .status}}{{.metadata.name}}{{"\n"}}{{end}}{{end}}' | xargs oc adm certificate approve
</pre>

#  Creación de nodos infraestructura
Editar configuración del nodo
<pre>
oc edit node nodoXinfraestructura.example.com
</pre>
edit label
node-role.kubernetes.io/worker: "" cambiar a infraestructura<br />
Revisar que en la consola, compute, nodes esten como rol "infraestructura" o en su defecto en "oc get nodes"<br />
Cambiar los pods de cluster Logging, ingress y monitoreo a los nodos infraestructura:<br />
https://docs.openshift.com/container-platform/4.5/machine_management/creating-infrastructure-machinesets.html
<br />
Agregarle label type=infraestructura a los nodos
<br />
Cambiar un proyecto a nodo infra:
<pre>
oc edit namespace namespace
</pre>
add label
<pre>
    openshift.io/node-selector: type=infraestructura
</pre>

Agregar machine config pool, para que el node reciba update
<pre>
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfigPool
metadata:
  name: infraestructura
spec:
  machineConfigSelector:
    matchExpressions:
      - {key: machineconfiguration.openshift.io/role, operator: In, values: [worker,infraestructura]}
  nodeSelector:
    matchLabels:
      node-role.kubernetes.io/infraestructura: ""
  paused: false
</pre>

# Escalado replicas de Ingress
<pre>
oc patch -n openshift-ingress-operator ingresscontroller/default --patch '{"spec":{"replicas": 4}}' --type=merge
</pre>

# Usando local storage
config SElinux<br />
Ejecutar en cada uno que use localstorage<br />
sudo chcon -R unconfined_u:object_r:svirt_sandbox_file_t:s0 /mnt/

#  Configure persistent volume registry
Cambiar operator a Managed
<pre>
oc patch configs.imageregistry.operator.openshift.io cluster --type merge --patch '{"spec":{"managementState":"Managed"}}'
</pre>
<pre>
oc edit configs.imageregistry/cluster
</pre>
Modificar dentro de spec, storage
<pre>
storage:
  pvc:
    claim:
</pre>
Al dejar en blanco automáticamente reclama un pvc de 100Gi

<pre>
oc patch config.imageregistry.operator.openshift.io/cluster --type=merge -p '{"spec":{"rolloutStrategy":"Recreate","replicas":2}}'
</pre>
NO ejecutar porque falla el push de docker, dejar con una replica



<pre>

cat << EOF | base64
    server $server iburst 
    server $server iburst
    driftfile /var/lib/chrony/drift
    makestep 1.0 3
    rtcsync
    logdir /var/log/chrony
EOF

cat 99-masters-chrony-configuration.yaml

apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  labels:
    machineconfiguration.openshift.io/role: master
  name: 99-masters-chrony-configuration
spec:
  config:
    ignition:
      config: {}
      security:
        tls: {}
      timeouts: {}
      version: 3.2.0
    networkd: {}
    passwd: {}
    storage:
      files:
      - contents:
          source: data:text/plain;charset=utf-8;base64,$BASE64
        mode: 420
        overwrite: true
        path: /etc/chrony.conf
  osImageURL: ""

cat 99-workers-chrony-configuration.yaml
apiVersion: machineconfiguration.openshift.io/v1
kind: MachineConfig
metadata:
  labels:
    machineconfiguration.openshift.io/role: worker
  name: 99-masters-chrony-configuration
spec:
  config:
    ignition:
      config: {}
      security:
        tls: {}
      timeouts: {}
      version: 3.2.0
    networkd: {}
    passwd: {}
    storage:
      files:
      - contents:
          source: data:text/plain;charset=utf-8;base64,$BASE64
        mode: 420
        overwrite: true
        path: /etc/chrony.conf
  osImageURL: ""

</pre>

#  Ejecutar pods con con privilegios elevados
crear SA
<pre>
oc create serviceaccount $SA.NAME
</pre>
vinculo SA a un security context constraints
opciones: anyuid,hostaccess,hostmount-anyuid,hostnetwork,node-exporter,nonroot,privileged,restricted
<pre>
oc adm policy add-scc-to-user $SCC.NAME system:serviceaccount:$projecto:$SA.NAME
</pre>
Agregar la nueva SA al deployment.

spec:

  containers:

  -name: XXX

  serviceAccountName: $SA.NAME


=== Fuentes usadas ===
https://itnext.io/guide-installing-an-okd-4-5-cluster-508a2631cbee <br />
https://docs.okd.io/latest/installing/installing_vsphere/installing-vsphere-network-customizations.html#installation-vsphere-config-yaml_installing-vsphere-network-customizations

https://docs.openshift.com/container-platform/4.7/installing/installing_bare_metal/installing-restricted-networks-bare-metal.html#installation-special-config-chrony_installing-restricted-networks-bare-metal
