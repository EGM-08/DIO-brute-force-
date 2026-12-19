# 🔐 Projeto Prático — Ataques de Força Bruta com Kali Linux

## 📌 Sobre o projeto

Este projeto tem como objetivo estudar e simular ataques de força bruta em um ambiente controlado, utilizando Kali Linux, Medusa e máquinas virtuais vulneráveis.

Foram exploradas técnicas de enumeração de serviços, identificação de usuários e testes de autenticação nos protocolos FTP e SMB, além de testes em uma aplicação web utilizando DVWA.

O projeto possui finalidade educacional, permitindo compreender vulnerabilidades relacionadas à autenticação e estudar formas de prevenção.

## 🎯 Objetivos

- Compreender o funcionamento de ataques de força bruta.
- Conhecer e utilizar a ferramenta Medusa.
- Realizar enumeração de serviços e usuários.
- Identificar vulnerabilidades em mecanismos de autenticação.
- Simular ataques contra serviços FTP, SMB e aplicações web.
- Analisar os resultados obtidos.
- Apresentar medidas de mitigação.

## 🛠️ Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Kali Linux | Sistema operacional utilizado nos testes. |
| VirtualBox | Virtualização do ambiente de laboratório. |
| Metasploitable 2 | Máquina virtual propositalmente vulnerável. |
| Nmap | Descoberta de hosts, portas e serviços. |
| Ping | Verificação de conectividade entre máquinas. |
| FTP | Acesso e interação com o serviço de transferência de arquivos. |
| Medusa | Simulação de tentativas automatizadas de autenticação. |
| DVWA | Aplicação web vulnerável para testes de segurança. |
| enum4linux | Enumeração de informações de sistemas SMB/Samba. |
| smbclient | Interação com compartilhamentos SMB. |
| less | Leitura e visualização de arquivos no terminal. |
| echo | Exibição e criação de conteúdo textual no terminal. |

## 🖥️ 1. Configuração do ambiente

O ambiente foi configurado utilizando o VirtualBox, com duas máquinas virtuais principais:

- **Kali Linux:** máquina utilizada para executar as ferramentas de auditoria.
- **Metasploitable 2:** máquina de destino utilizada para os testes de segurança, no endereço `192.168.56.102`.

Foi configurada uma rede Host-only para permitir a comunicação entre as máquinas virtuais em um ambiente isolado.

### Verificação de conectividade

Foi utilizado o comando `ping` para verificar a comunicação entre as máquinas:

```bash
ping -c 3 192.168.56.102
```

O parâmetro `-c 3` determina que sejam enviados três pacotes ICMP. Os três pacotes foram respondidos, sem perda, confirmando a comunicação entre o Kali Linux e a máquina de destino.

![Verificação de conectividade com ping](images/01-ping.jpg)

## 🔎 2. Enumeração e reconhecimento

A etapa de reconhecimento teve como objetivo identificar os serviços disponíveis na máquina de destino e obter informações relevantes para os testes posteriores.

### Nmap

O Nmap foi utilizado para identificar portas abertas, serviços e versões:

```bash
nmap -sV -p 21,22,80,139,445 192.168.56.102
```

Foram identificados, entre outros, os seguintes serviços:

| Porta | Serviço | Versão identificada |
|---|---|---|
| 21/tcp | FTP | vsftpd 2.3.4 |
| 22/tcp | SSH | OpenSSH 4.7p1 |
| 80/tcp | HTTP | Apache httpd 2.2.8 |
| 445/tcp | SMB | Samba smbd 3.X - 4.X |

A porta 139/tcp, do serviço NetBIOS associado ao SMB, também foi incluída na verificação. Essa etapa permitiu selecionar os serviços FTP, HTTP e SMB para os testes seguintes.

![Enumeração de serviços com Nmap](images/02-nmap.jpg)

## 📁 3. Testes no serviço FTP

O FTP (File Transfer Protocol) é um protocolo utilizado para transferência de arquivos entre sistemas.

Primeiro, foram criadas wordlists simples com usuários e senhas comuns de laboratório:

```bash
echo -e 'user\nmsfadmin\nadmin\nroot' > users.txt
echo -e '123456\npassword\nadmin\nmsfadmin' > pass.txt
```

![Criação das wordlists do FTP](images/03-wordlists-ftp.jpg)

Em seguida, o Medusa foi utilizado para simular tentativas automatizadas de autenticação no serviço FTP:

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6
```

![Execução do Medusa no FTP](images/04-medusa-ftp.jpg)

### Análise

O Medusa encontrou a credencial válida `msfadmin` / `msfadmin`, indicada na saída como `[SUCCESS]`. Para validar o resultado, foi realizado o acesso manual ao FTP com essa credencial, e o servidor respondeu `230 Login successful`, confirmando a autenticação.

O resultado demonstra o risco de utilizar senhas iguais ao nome de usuário ou credenciais padrão/fáceis de adivinhar, principalmente em serviços que permitem várias tentativas sem bloqueio.

![Validação manual do login no FTP](images/05-login-ftp.jpg)

## 🌐 4. Testes de autenticação Web — DVWA

O DVWA (Damn Vulnerable Web Application) é uma aplicação web propositalmente vulnerável, desenvolvida para fins educacionais e para a prática de testes de segurança.

Nesta etapa, foi tentada a automação de tentativas de login no formulário do DVWA com o Medusa:

```bash
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  -m 'FAIL=Login failed' -t 6
```

![Tentativa de automação no DVWA com Medusa](images/06-medusa-dvwa.jpg)

### Análise

Durante a execução, o Medusa exibiu repetidamente o aviso `WARNING: Invalid method`, indicando que os parâmetros `PAGE`, `FORM` e `FAIL` não foram reconhecidos da forma informada pelo módulo HTTP utilizado.

Como consequência, a ferramenta marcou várias combinações diferentes de usuário e senha como `[SUCCESS]`, inclusive combinações incompatíveis entre si. Esses resultados são **falsos positivos** e não comprovam autenticação válida no DVWA.

Essa etapa foi importante para demonstrar que o resultado de uma ferramenta automatizada precisa ser validado: sem configurar corretamente o método, a página, os campos do formulário e o critério de falha, a saída pode indicar sucesso mesmo quando o login não ocorreu. Para concluir esse cenário, o teste deve ser refeito com a sintaxe correta do módulo e cada credencial encontrada deve ser confirmada manualmente no formulário.

## 🗂️ 5. Enumeração e testes em SMB

O SMB (Server Message Block) é um protocolo utilizado para compartilhamento de arquivos, impressoras e outros recursos em redes.

### Enumeração com enum4linux

O enum4linux foi utilizado para enumerar informações do serviço SMB/Samba. A saída foi salva em arquivo com `tee` e depois visualizada com `less`:

```bash
enum4linux -a 192.168.56.102 | tee enum4_output.txt
less enum4_output.txt
```

A enumeração revelou uma lista extensa de contas do sistema, incluindo usuários como `user`, `msfadmin`, `service`, `root`, `ftp`, `www-data` e `tomcat55`. Isso demonstra como a exposição de informações pelo SMB pode ajudar na identificação de usuários para testes posteriores de autenticação.

![Usuários identificados pelo enum4linux](images/07-enum4linux-usuarios.jpg)

### Password spraying com Medusa

A partir dos usuários identificados, foram criadas listas reduzidas para um teste de password spraying, no qual poucas senhas comuns são testadas contra alguns usuários:

```bash
echo -e 'user\nmsfadmin\nservice' > smb_users.txt
echo -e 'password\n123456\nWelcome123\nmsfadmin' > senhas_spray.txt
```

![Criação das wordlists do SMB](images/08-wordlists-smb.jpg)

O teste foi executado com o módulo `smbnt` do Medusa:

```bash
medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

![Password spraying no SMB com Medusa](images/09-medusa-smb.jpg)

### Validação com smbclient

A credencial encontrada foi validada listando os compartilhamentos SMB:

```bash
smbclient -L //192.168.56.102 -U msfadmin
```

Foram identificados compartilhamentos como `print$`, `tmp`, `opt`, `IPC$`, `ADMIN$` e `msfadmin`, além do grupo de trabalho `WORKGROUP` e do servidor `METASPLOITABLE`.

![Compartilhamentos SMB identificados com smbclient](images/10-smbclient-compartilhamentos.jpg)

### Análise

O password spraying encontrou a credencial válida `msfadmin` / `msfadmin`, indicada como `[SUCCESS (ADMIN$ - Access Allowed)]`. A validação com o `smbclient` confirmou o acesso e permitiu enumerar os compartilhamentos disponíveis.

O resultado mostra como a combinação de enumeração de usuários, senhas fracas ou padrão e ausência de limitação de tentativas pode levar ao acesso não autorizado a compartilhamentos de rede.

## 🛡️ 6. Medidas de mitigação

Os ataques de força bruta exploram mecanismos de autenticação que permitem tentativas repetidas de acesso, principalmente quando são utilizadas senhas fracas ou não existem mecanismos adequados de proteção.

Algumas medidas que ajudam a reduzir esses riscos são:

| Risco identificado | Medida de mitigação |
|---|---|
| Senhas fracas | Implementar políticas de senhas fortes. |
| Tentativas ilimitadas | Implementar limitação de tentativas de autenticação. |
| Enumeração de usuários | Restringir a exposição de informações desnecessárias. |
| Falta de monitoramento | Monitorar logs e tentativas suspeitas. |
| Acesso não autorizado | Aplicar controles de acesso e permissões adequadas. |
| Credenciais comprometidas | Utilizar autenticação multifator (MFA), quando disponível. |
| Serviços expostos | Restringir portas e serviços por meio de firewall. |

## 📚 7. Conclusão

A realização deste projeto permitiu compreender melhor o funcionamento dos ataques de força bruta e a importância dos mecanismos de autenticação na segurança de sistemas.

Nos testes de FTP e SMB, o Medusa encontrou a credencial fraca `msfadmin` / `msfadmin`, e os acessos foram validados manualmente com FTP e `smbclient`. No cenário web com DVWA, a configuração incorreta dos parâmetros do módulo HTTP gerou falsos positivos, mostrando a importância de interpretar e validar os resultados das ferramentas automatizadas.

Durante as atividades, foram utilizadas ferramentas de reconhecimento, enumeração e auditoria, como Nmap, Medusa, enum4linux e smbclient. Além da utilização prática das ferramentas, o projeto contribuiu para o desenvolvimento de conhecimentos sobre identificação de vulnerabilidades, análise de serviços e medidas de mitigação.

## ⚠️ Aviso legal

Este projeto foi desenvolvido exclusivamente para fins educacionais, utilizando ambientes virtuais controlados e sistemas vulneráveis destinados à prática de segurança da informação.

As técnicas demonstradas não devem ser utilizadas contra sistemas, redes ou serviços sem autorização expressa de seus responsáveis.

## 👨‍💻 Autor

Projeto desenvolvido por Enzo Galban, como parte dos estudos práticos em Cibersegurança, com foco em reconhecimento, enumeração, autenticação e auditoria de segurança.

