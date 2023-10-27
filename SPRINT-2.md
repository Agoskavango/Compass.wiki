DESAFIO 1

**Instalar o Docker**

O primeiro passo é preciso abilitar os repositórios. para isso precisa do seguinte pacote:
dnf install -y dnf-utils zip unzip
dnf config-manager --add-repo=https://download.docker.com/linux/centos/docker-ce.repo

Depois de tudo certo Instalar o Docker. Usar os seguintes comandos:

dnf remove -y runc - Este vai remover qualquer versão antiga que voce pode ter. Depoi disso so intalar.

dnf install -y docker-ce --nobest

Configure o Disco (Optional) comandos:

MOUNT_POINT=/var/lib/docker
DISK_DEVICE=/dev/sdb

# New partition for the whole disk. Adciona uma nova partição.
echo -e "n\np\n1\n\n\nw" | fdisk ${DISK_DEVICE}

Adciona o sistema de arquivo.
mkfs.xfs -f ${DISK_DEVICE}1

# Mount it using the UUID of the VirtualBox virtual disk.
# rm -Rf /var/lib/docker
# mkdir /var/lib/docker
UUID=`blkid -o export ${DISK_DEVICE}1 | grep UUID | grep -v PARTUUID`
mkdir ${MOUNT_POINT}
echo "${UUID}  ${MOUNT_POINT}    xfs    defaults 1 2" >> /etc/fstab
mount ${MOUNT_POINT}

Depois termina a configurações do docker.

Por fim Habilite e comece o Docker.

# systemctl enable docker.service
# systemctl start docker.service

Para conseguir informações sobre o docker segue os seguintes comandos. 

# systemctl status docker.service
# docker info
# docker version

Você esta pronto para começar a usar o docker!!!

DESAFIO 2

