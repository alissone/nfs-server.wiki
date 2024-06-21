## Setup

<br>

| Dispositivo | Specs | 
| --- | --- | 
| Roteador | TP-Link Archer EX220 (Wifi 6), firmware stock | 
| Servidor | Thinkpad T440  i5, 12Gb RAM - Xubuntu 24.04 LTS (instalação limpa) | 
| | Conectado via Cat5 cable, SSD SATA M.2 16Gb | 
| Cliente Mac OS | Macbook Air M1 16Gb - Mac OS Ventura 13.4.1 | 
| | Conexao Wifi 6 onboard (5Ghz), SSD onboard | 
| Cliente Windows | Ryzen 5900X, 128Gb RAM - Windows 10 Pro 22H2  | 
| | Conectado via Ugreen AX1800 Dual-Band Wireless Adapter (5Ghz), NVME 1.0Tb PCIe 3 | 

<br>

## Instalando pacotes

Primeiramente iremos instalar o NFS com o comando `sudo apt install nfs-kernel-server`

<img width="1600" src="https://github.com/alissone/nfs-server/assets/6274136/d4adbe97-dca6-429a-bc28-d34c0099b4e7">

Depois disso, iremos criar a pasta onde iremos hospedar os arquivos que serão servidos.
<img width="1600" src="https://github.com/alissone/nfs-server/assets/6274136/51240dd8-b51c-4c32-aeb4-e0e40824dc92">

Instale o editor de texto de sua preferência para modificar os arquivos de configuração.

<img width="1600" src="https://github.com/alissone/nfs-server/assets/6274136/76627c21-40f8-4b43-a733-7bb8a2d7b786">

## Configurando o nfs

Abra o arquivo `/etc/exports`:

<img width="1600" src="https://github.com/alissone/nfs-server/assets/6274136/deeb688d-af96-46d5-85cd-dbffa4938e4a">

Adicione sua pasta criada anteriormente no final do arquivo com as permissões

```bash
/intranet *(rw,sync,no_subtree_check,no_root_squash)
```

<img width="1600" src="https://github.com/alissone/nfs-server/assets/6274136/c4480160-2b20-41f8-92d9-f4cda745f8f5">

Vamos negar todas as permissões no arquivo `/etc/hosts.deny`:

<img width="1600" src="https://github.com/alissone/nfs-server/assets/6274136/7d233ce3-41d1-41bd-b9d0-6fe302823f64">

E permitir alguns acessos no arquivo `/etc/hosts.allow`:

<img width="1600" src="https://github.com/alissone/nfs-server/assets/6274136/c0efbe50-364e-4859-89ac-b4448a95e74a">

Obtivemos um status de falha ao reiniciar o service. Isso se deve a uma linha errada no arquivo `/etc/exports`

<img width="1600" src="https://github.com/alissone/nfs-server/assets/6274136/95243684-498a-4480-ba3f-522984605a6d">

Corrigimos a linha em questão para remover o espaço desnecessário.

<img width="1600" src="https://github.com/alissone/nfs-server/assets/6274136/7f60ef7c-d0ab-495c-8624-3a9154a4dad5">

Agora sim, o início do serviço foi bem sucedido.

<img width="1600" src="https://github.com/alissone/nfs-server/assets/6274136/34896a1e-4b98-48fb-b6a7-3c57262d4f84">

Aqui, abrimos o status da rede para verificar qual o IP local da máquina em que estamos.

<img width="1600" src="https://github.com/alissone/nfs-server/assets/6274136/521aac61-8b77-4d9d-9c38-88c1c0222b89">

Podemos também listar os pontos de montagem para ver se estão apontados para a pasta correta, usando `showmount -e` e `getfacl /intranet`

<img width="1600" src="https://github.com/alissone/nfs-server/assets/6274136/c3195b3c-66fc-4293-9bf5-6075c54b8e6c">

<img width="1372" alt="image" src="https://github.com/alissone/nfs-server/assets/6274136/02565549-46ed-41ec-a3cd-36ae47a4152f">

E podemos utilizar o comando `watch -n 1 tail /var/log/syslog` para monitorar tentativas de conectar-se.
<img width="1600" src="https://github.com/alissone/nfs-server/assets/6274136/d4736bca-50b2-4dd5-b933-2543dadb762a">

Podemos verificar que no cliente, os endereços de IP permitidos estão incorretos.

<img width="773" alt="image" src="https://github.com/alissone/nfs-server/assets/6274136/00443e0c-dec5-466c-9d03-9b50657ee1cd">

Vamos corrigi-los no arquivo abaixo.

<img width="1600" src="https://github.com/alissone/nfs-server/assets/6274136/218242fe-3c7f-4d69-b00e-91b0579f231b">

<img width="1600" src="https://github.com/alissone/nfs-server/assets/6274136/da5c27ed-4ff3-4254-9ce4-fb591b953b3d">

Validamos os exports novamente com `sudo exportfs -av` e `sudo exportfs -s` e reiniciamos o service com `sudo /etc/init.d/nfs-kernel-server restart`

<img width="869" alt="image" src="https://github.com/alissone/nfs-server/assets/6274136/f20abde9-0d3f-4be2-b3ad-35da9a5d5668">

## Testando o sistema de arquivos

Vamos criar um arquivo de testes no servidor

<img width="512" src="https://github.com/alissone/nfs-server/assets/6274136/81752bec-efb6-4dd3-96f1-1f4c940c81b4">

<img width="1600" src="https://github.com/alissone/nfs-server/assets/6274136/7f9201fd-ae1a-41b3-8201-a44d21490b33">

## Conectando a um cliente com Mac OS

Para conectar no cliente com Mac OS Ventura, utilize o comando `sudo mount -o vers=3,rw -o resvport -t nfs 192.168.200.131:/intranet /Volumes/intranet`

<img width="1600" src="https://github.com/alissone/nfs-server/assets/6274136/39cd7e76-cd93-4d10-a840-0437e3ef3738">

Vamos analisar a sintaxe do comando utilizado:

`sudo mount 192.168.200.131:/intranet /Volumes/intranet` → Monta um volume em um diretorio no linux (`sudo mount origem destino`)

`-t nfs` → O argumento `-t` define o tipo de sistema de arquivos, no nosso caso `nfs`. De acordo com o manual:


> **-t, --types fstype**
> 
> The argument following the -t is used to indicate the
> filesystem type. The filesystem types which are currently
> supported depend on the running kernel. See /proc/filesystems and /lib/modules/$(uname -r)/kernel/fs for a complete list of
> the filesystems. The most common are ext2, ext3, ext4, xfs, btrfs, vfat, sysfs, proc, nfs and cifs.

`-o vers=3,rw` → Utilizamos a versão 3 (ultima compativel com o cliente MacOS) com permissoes de leitura e escrita (`rw`)

`-o resvport` → Utilizado no [caso](https://superuser.com/questions/254339/how-to-mount-nfs-export-on-mac-os-x) de o servidor não mostrar `Access Denied` nos logs mas o cliente mostrar `Operation Not Permitted`. De acordo com o manual:

> **resvport**
> 
> Use a reserved socket port number. This is useful for mounting
> servers that require clients to use a reserved port number

A conexão foi bem sucedida e agora é possível visualizar o nosso arquivo de testes através do cliente.

<img width="1600" alt="Screenshot 2024-06-21 at 11 39 13" src="https://github.com/alissone/nfs-server/assets/6274136/4b549b9a-8594-4c92-8953-7d596900f315">

Também é possível adicionar arquivos diretamente do cliente que aparecerão também nas outras máquinas conectadas.

<img width="1600" src="https://github.com/alissone/nfs-server/assets/6274136/1fb86438-7678-49f5-bc63-128dcef2bd17">

## Conectando a um cliente com Windows 10

No Menu iniciar, pesquise por "Turn Windows features on or off"

<img width="525" alt="2024-06-21 15_21_20-C__Windows_system32_cmd exe" src="https://github.com/alissone/nfs-server/assets/6274136/0fb66b7a-1aaf-4da4-ba99-de1c15b7a711">

Selecione "Servies for NFS" e habilite "Client for NFS"

<img width="525" alt="2024-06-21 15_22_31-Windows Features" src="https://github.com/alissone/nfs-server/assets/6274136/c8ec2186-8da7-4f53-9dae-64546341517b">

Depois, conecte no seu servidor com o comando `mount -o "nolock,sec=sys" {ip}:/{pasta} {unidade}:`

<img width="525" alt="2024-06-21 15_21_02-C__Windows_system32_cmd exe" src="https://github.com/alissone/nfs-server/assets/6274136/a71a1e77-9e8f-42be-abcb-ab638405d6a8">

O dispositivo aparecera no Windows Explorer

<img width="525" alt="2024-06-21 15_51_45-Linux" src="https://github.com/alissone/nfs-server/assets/6274136/264d48c6-d2e7-4e2c-8276-2d32856a2354">

Por nao existir `rsync` nativamente no Windows, testamos a velocidade de leitura no Windows Explorer, que ficou entre 6 MB/s e 7 MB/s em todos os arquivos testados

<img width="525" alt="2024-06-21 15_52_23-95% complete" src="https://github.com/alissone/nfs-server/assets/6274136/2764469a-4035-4411-a6ca-f7b7cfbe3369">

Note que neste caso, o limite de velocidade provavelmente esta no **drive** de destino do servidor NFS, e nao na conexao de rede ou no sistema operacional.

Podemos validar isso utilizando testes de velocidade:

Para teste de upload/download, usamos o [SpeedTest](https://www.speedtest.net/pt)

Para teste de velocidade de leitura/escrita em disco, usamos o comando

```
sudo fio --directory=/home/alisson/lib --name=seqread --ioengine=posixaio --rw=read --bs=4k --numjobs=1 --size=1g --iodepth=1 --runtime=30 --time_based --end_fsync=1
```

*Trocamos `posixio` por `windowsio` no Windows
*Os resultados `@1` e `@4` sao com `numjobs=1` e `numjobs=4`, respectivamente

<br><br>

| Dispositivo | Teste | Resultado |
| ----------- | ----- | --------- |
| Windows | SpeedTest | <img width="240" alt="2024-06-21 16_05_29-Speedtest by Ookla - Teste de Velocidade de Conexão da Internet" src="https://github.com/alissone/nfs-server/assets/6274136/aea16ca0-c989-443b-8037-381b771921af"> |
| Mac | SpeedTest | <img width="240" alt="image" src="https://github.com/alissone/nfs-server/assets/6274136/1fb4f5a0-6d52-4c04-86ac-72fd4bde38d7"> |
| Linux | SpeedTest | <img width="240" alt="image" src="https://github.com/alissone/nfs-server/assets/6274136/528ff6eb-ab2c-434d-b179-08f7352ea18b"> |
| Windows | Fio @ 1 - MiB/s | 1277 MiB/s|
| Mac | Fio @ 1 - MiB/s | 1003 MiB/s |
| Linux | Fio @ 1 - MiB/s |  147 MiB/s | 
| Windows | Fio @ 4 - MiB/s | 2047 MiB/s |
| Mac | Fio @ 4 - MiB/s | 1311 MiB/s |
| Linux | Fio @ 4 - MiB/s |  53 MiB/s | 
| Windows | Fio @ 1 - IOPS | 171,0k |
| Mac | Fio @ 1 - IOPS | 257k IOPS |
| Linux | Fio @ 1 - IOPS | 37,7k IOPS | 
| Windows | Fio @ 4 - IOPS | 67,9k IOPS |
| Mac | Fio @ 4 - IOPS | 83,2k IOPS |
| Linux | Fio @ 4 - IOPS | 13,9k IOPS | 

<br><br>

## Testes Propostos

Script utilizado para benchmark com Linux → Mac OS

![image](https://github.com/alissone/nfs-server/assets/6274136/e8133bd8-3966-44dd-b750-3b49fb982252)

<br>

Resultados (tempo)

| File | File Size | Transfer Speed | Transfer Time | Total Bytes Sent | Total Bytes Received |
| --- | --- | --- | --- | --- | --- |
| 1MB.dat | 1.05 MB | 1.63 MB/s | 0:00:00 | 1.05 MB | 35 B |
| 10MB.dat | 10.49 MB | 3.88 MB/s | 0:00:02 | 10.49 MB | 35 B |
| 50MB.dat | 52.43 MB | 5.11 MB/s | 0:00:09 | 52.44 MB | 35 B |
| 100MB.dat | 104.86 MB | 5.15 MB/s | 0:00:19 | 104.88 MB | 35 B |
| 1GB.dat | 1.05 GB | 6.01 MB/s | 0:02:46 | 1.05 GB | 35 B |
| 10GB.dat | 10.09 GB | 6.77 MB/s | 0:21:03 | 10.09 GB | 35 B |

<br>

<details>
<summary> Saida no terminal </summary>

`sudo ./benchmark.sh`

```
sending incremental file list
1MB.dat
          1.05M 100%    1.63MB/s    0:00:00 (xfr#1, to-chk=0/1)

Number of files: 1 (reg: 1)
Number of created files: 0
Number of deleted files: 0
Number of regular files transferred: 1
Total file size: 1.05M bytes
Total transferred file size: 1.05M bytes
Literal data: 1.05M bytes
Matched data: 0 bytes
File list size: 0
File list generation time: 0.002 seconds
File list transfer time: 0.000 seconds
Total bytes sent: 1.05M
Total bytes received: 35

sent 1.05M bytes  received 35 bytes  699.31K bytes/sec
total size is 1.05M  speedup is 1.00

real	0m0.664s
user	0m0.012s
sys	0m0.033s
sending incremental file list
10MB.dat
         10.49M 100%    3.88MB/s    0:00:02 (xfr#1, to-chk=0/1)

Number of files: 1 (reg: 1)
Number of created files: 1 (reg: 1)
Number of deleted files: 0
Number of regular files transferred: 1
Total file size: 10.49M bytes
Total transferred file size: 10.49M bytes
Literal data: 10.49M bytes
Matched data: 0 bytes
File list size: 0
File list generation time: 0.008 seconds
File list transfer time: 0.000 seconds
Total bytes sent: 10.49M
Total bytes received: 35

sent 10.49M bytes  received 35 bytes  3.00M bytes/sec
total size is 10.49M  speedup is 1.00

real	0m2.645s
user	0m0.024s
sys	0m0.112s
sending incremental file list
50MB.dat
         52.43M 100%    5.11MB/s    0:00:09 (xfr#1, to-chk=0/1)

Number of files: 1 (reg: 1)
Number of created files: 1 (reg: 1)
Number of deleted files: 0
Number of regular files transferred: 1
Total file size: 52.43M bytes
Total transferred file size: 52.43M bytes
Literal data: 52.43M bytes
Matched data: 0 bytes
File list size: 0
File list generation time: 0.001 seconds
File list transfer time: 0.000 seconds
Total bytes sent: 52.44M
Total bytes received: 35

sent 52.44M bytes  received 35 bytes  4.99M bytes/sec
total size is 52.43M  speedup is 1.00

real	0m9.832s
user	0m0.076s
sys	0m0.463s
sending incremental file list
100MB.dat
        104.86M 100%    5.15MB/s    0:00:19 (xfr#1, to-chk=0/1)

Number of files: 1 (reg: 1)
Number of created files: 1 (reg: 1)
Number of deleted files: 0
Number of regular files transferred: 1
Total file size: 104.86M bytes
Total transferred file size: 104.86M bytes
Literal data: 104.86M bytes
Matched data: 0 bytes
File list size: 0
File list generation time: 0.001 seconds
File list transfer time: 0.000 seconds
Total bytes sent: 104.88M
Total bytes received: 35

sent 104.88M bytes  received 35 bytes  5.38M bytes/sec
total size is 104.86M  speedup is 1.00

real	0m19.487s
user	0m0.150s
sys	0m0.932s
sending incremental file list
1GB.dat
          1.05G 100%    6.01MB/s    0:02:46 (xfr#1, to-chk=0/1)

Number of files: 1 (reg: 1)
Number of created files: 1 (reg: 1)
Number of deleted files: 0
Number of regular files transferred: 1
Total file size: 1.05G bytes
Total transferred file size: 1.05G bytes
Literal data: 1.05G bytes
Matched data: 0 bytes
File list size: 0
File list generation time: 0.001 seconds
File list transfer time: 0.000 seconds
Total bytes sent: 1.05G
Total bytes received: 35

sent 1.05G bytes  received 35 bytes  6.30M bytes/sec
total size is 1.05G  speedup is 1.00

real	2m46.535s
user	0m1.427s
sys	0m9.610s
```
</details>