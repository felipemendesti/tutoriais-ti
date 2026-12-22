# Montagem permanente de compartilhamento SMB no Linux

Tutorial para montar automaticamente um compartilhamento Windows ou Samba em distribuições Debian e Ubuntu, utilizando CIFS e `/etc/fstab`.

## 1. Instalar o pacote CIFS

```bash
sudo apt update
sudo apt install cifs-utils
```

## 2. Criar o ponto de montagem

```bash
sudo mkdir -p /mnt/rede_windows
```

## 3. Configurar as credenciais

```bash
sudo mkdir -p /etc/samba
sudo nano /etc/samba/credenciais.txt
```

Insira as credenciais do usuário autorizado no servidor SMB:

```ini
username=SEU_USUARIO
password=SUA_SENHA
```

> **Atenção:** substitua os valores de exemplo. Nunca publique credenciais reais no GitHub.

Proteja o arquivo:

```bash
sudo chown root:root /etc/samba/credenciais.txt
sudo chmod 600 /etc/samba/credenciais.txt
```

## 4. Configurar a montagem permanente

Verifique o UID do usuário local com `id -u` (execute sem `sudo`). Neste exemplo, o UID é `1000`.

Faça uma cópia de segurança e edite o arquivo:

```bash
sudo cp -a /etc/fstab /etc/fstab.bak
sudo nano /etc/fstab
```

Adicione a seguinte linha ao final do arquivo:

```fstab
//192.168.1.100/Documentos /mnt/rede_windows cifs credentials=/etc/samba/credenciais.txt,iocharset=utf8,uid=1000,_netdev,nofail 0 0
```

| Parâmetro | Finalidade |
| --- | --- |
| `//192.168.1.100/Documentos` | Endereço do compartilhamento SMB |
| `/mnt/rede_windows` | Diretório local de montagem |
| `cifs` | Tipo de sistema de arquivos |
| `credentials` | Caminho do arquivo de credenciais |
| `iocharset=utf8` | Codificação de caracteres |
| `uid=1000` | UID local apresentado para arquivos quando aplicável |
| `_netdev` | Identifica a montagem como dependente da rede |
| `nofail` | Permite continuar a inicialização caso a montagem falhe |
| `0 0` | Desabilita dump e verificação fsck para esta montagem |

> Ajuste o IP, o nome do compartilhamento e o UID conforme seu ambiente. As permissões no servidor SMB continuam sendo necessárias.

## 5. Testar a configuração

Em sistemas com systemd, recarregue a configuração e monte o compartilhamento:

```bash
sudo systemctl daemon-reload
sudo mount /mnt/rede_windows
```

Verifique se a montagem foi realizada:

```bash
findmnt --mountpoint /mnt/rede_windows
ls -la /mnt/rede_windows
```

Após reiniciar o computador, execute novamente `findmnt --mountpoint /mnt/rede_windows` para validar a montagem automática.

## 6. Solução de problemas

- **Permission denied:** confira as credenciais e as permissões do compartilhamento no servidor.
- **Host indisponível:** confira a conectividade, o endereço IP e a disponibilidade da porta TCP 445.
- **Falha na inicialização:** verifique a disponibilidade da rede e os registros do sistema. A opção `nofail` evita que a montagem seja obrigatória para a inicialização, mas não garante novas tentativas automáticas.

Para consultar mensagens do kernel relacionadas ao CIFS:

```bash
sudo journalctl -k -b | grep -i cifs
```

Para desmontar manualmente:

```bash
sudo umount /mnt/rede_windows
```

## Referências

- [Manual mount.cifs](https://man7.org/linux/man-pages/man8/mount.cifs.8.html)
- [Manual fstab](https://man7.org/linux/man-pages/man5/fstab.5.html)

---

**Nexus TI Solutions** — Documentação técnica de infraestrutura Linux e redes.
