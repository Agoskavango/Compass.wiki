DESAFIO 1

Realizar a instalação de um servidor Oracle Linux 8.x em uma virtual box.

1. O primeiramente antes de Instala o Virtual Box, verifica se o processador da sua maquina ja vem com virtualização ativada. No meu caso, meu processador não estava ativada.
Para ativar: Entra na BIOS da sua maquina e ativa ela. Com a virtualização ativada segue para o segundo passo.

2.Baixe e instale o Virtual Box a cessando : “virtualbox.org”. 

3. Abra o Virtual Box e clique em "Novo" para criar uma nova máquina virtual.

4. Dê um nome para a máquina virtual (no meu caso: VM01).

5. Selecione "Linux" como o tipo e "Oracle (64-bit)" como a versão.

Aloque a quantidade de memória RAM desejada. Recomenda-se pelo menos 2 GB. Mas no meu caso por limitação de memoria não conseguia reservar o mínimo. deixei 1.8 GB. 

6. Crie um disco rígido virtual (O meu criado foi de 100gb).

7. Na máquina virtual recém-criada na lista e clique em "Configurações". Vá para a seção "Sistema" e aumente a ordem de inicialização para que o CD/DVD-ROM esteja no topo da lista. Vá para a seção "Armazenamento" e, na controladora SATA, clique no ícone do CD/DVD e selecione "Escolha um arquivo de disco ótico virtual". Selecione o arquivo ISO do Oracle Linux 8.x que você baixou anteriormente.

8. Aguarde ate a instalação terminar. depois disso inicia a sua maquina virtual.

DESAFIO 2

Reinstalar a VM sem interface gráfica, instalar uma nova VM, configurar IP fixo nos dois servidores, criar um NFS do servidor 1 para o servidor 2. 

1.Para instalar uma nova Maquina virtual segue os mesmo passos acima.
2.Inicie a VM e siga as instruções de instalação do Oracle Linux 8.x. 
3.No painel Procure "LINUX with GUI". clique nele e selecione a opção de instalação mínima.
4.Repete todos processos na instalação de uma segunda máquina.

"configurar IP fixo nos dois servidores"

1. Altere o Ip da maquina usando o seguinte comando:
su nmcli con mod enp0s3 ipv4.addresses 192.168.1.100 (neste caso voce coloca o ip que desejar)
2. defina o seu gateway. comando: 
su nmcli con mod enp0s3 ipv4.gateway 192.168.1.1 (coloque o gateway do roteador)
3. defina o seu DNS. comando: su nmcli mod enp0s3 ipv4.dns "8.8.8.8.8.8.4.4"
4. Agora para deixar p IP configurado como estatico degite o seguinte comando: 
su nmcli con mod enp0s3 ipv4.method manual
5. Reinicia a rede como o comando: 
su nmcli con up enp0s3
6.Para ver se o Ip está realmente fixo, comando:
su nmcli con show ipv4.method 
se aparecer o method manual é porque esta fixo.

criar um NFS do servidor 1 para o servidor 2. 

1. Instale o NFS nas duas maquinas virtuais, usando o comando:
sudo dnf install nfs-itils
2. Cria uma pasta pasta na Maquina1, comando:
sudo mkdir (nome da pasta)
3.Abra o arquivom : 
sudo nano /etc/exports
Ele estará vazio. coloque o nome da pasta que criou e quer compartilhar, seguido do IP da maquina2, e as permissões necessarias. salva o Arquivo.
4. digite o comando:
sudo systemctl restart nfs-server
5. Na maquina2 crie uma pasta também.
6.usa o comando:
sudo mount -t nfs (Ip da maquina1:/pasta criada na maquina2.


DESAFIO 3

Na VM01 - Instalar o Mariadb, na VM02 - Instalar o Wordpress, no NFS salvar os estaticos do wordpress.

INSTALAR MARIADB NA VM1.

1. Atualizar o Sistema, comando:
sudo dnf update
2. Instalar o MariaDB :sudo dnf install mariadb-server
Inicie o serviço do MariaDB e habilite-o para ser iniciado automaticamente durante a inicialização:
sudo systemctl start mariadb
sudo systemctl enable mariadb
3. Configurar o MariaDB. comando:
sudo mysql_secure_installation
4. Verificar a Instalação, comando:
sudo systemctl status mariadb
5. Acessar o MariaDB
mysql -u root -p

INSTALAT WORDPRESS NA VM2
Não concluido ainda.





