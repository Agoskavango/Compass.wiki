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

[Primeiro etapa: Precisamos primeiramente criar nossa imagem do banco de dados. 
sudo su
docker pull postgres sql

Podemos conferir se instalação deu certo executando o comando

docker images

É importante entendermos para que usaremos volumes para isso vamos rodar um container com nosso postgre utilizando o comando docker run sem a utilização de um volume para entendermos melhor a importancia dele. Então rodamos nossa imagem em um container dessa forma abaixo:

docker run -e POSTGRES_PASSWORD=123 --name postgresSemvolume -d postgres:latest

rodamos nosso container e definimos a senha do nosso usuario postgres como sendo 123. Podemos verificar se nosso container está rodando digitando o comando

docker ps

Agora podemos entrar no bash do no nosso container com o comando:

docker exec -it postgresSemVolume bash

Já estamos dentro do nosso container, vamos então conectar no nosso banco para podermos criar uma tabela e inserir dados na mesma atentesse aos atributos que iremos passar no comando, (-h) significa nosso host no caso localhost, (-U) nosso usuario como nenhum foi definido podemos utilizar o base 'postgres' e por final (-W) a senha que definimos quando rodamos nosso container

psql -h localhost -U postgres -W

Após entrar com o comando o console irá pedir sua senha após digitar voce já estará dentro do postgre, podemos conferir se temos alguma tabela criada usando o comando: \l e veremos que existe o database padrao postgres, posteriormente podemos usar \dt e conferir que tambem não existe nenhuma tabela no momento
Certo, então vamos criar uma nova tabela que irei chamar de pessoa, além disso criarei duas colunas sendo a primeira o ID, e o nome:

create table pessoa(id INTEGRER PRIMARY KEY, nome VARCHAR);

Nossa tabela foi criada, podemos ve-la digitando \dt novamente, agora podemos inserir dados nessa tabela da seguinte forma:

insert into pessoa values(1, 'natan');


