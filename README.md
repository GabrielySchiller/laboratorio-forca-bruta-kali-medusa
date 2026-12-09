# Laboratório de Testes de Força Bruta com Kali Linux e Medusa

Projeto prático de cibersegurança que tem como objetivo compreender, na prática, o funcionamento de tentativas de autenticação por força bruta e *password spraying*, utilizando Kali Linux, Medusa e ambientes vulneráveis (Metasploitable 2 e DVWA — Damn Vulnerable Web Application).

O laboratório envolve a configuração de máquinas virtuais, a execução e documentação de testes controlados nos serviços FTP, formulários web e SMB, além da análise dos resultados obtidos.

Também busca compreender os riscos envolvidos nesses cenários e estudar medidas de prevenção, como políticas de senhas fortes, limitação de tentativas de login, monitoramento de autenticações e bloqueio de acessos suspeitos.

### 1. Preparação do ambiente virtual

Foi utilizado o **Oracle VM VirtualBox** para criar e configurar duas máquinas virtuais que serão utilizadas no laboratório:

- **Kali Linux:** sistema operacional utilizado para executar as ferramentas de análise e os testes de segurança.
- **Metasploitable 2:** máquina virtual vulnerável utilizada como ambiente de testes.

As duas máquinas virtuais foram armazenadas em um HD externo para economizar espaço no armazenamento interno SSD do computador.

<img width="1911" height="1012" alt="01  VMs criadas no VirtualBox (Kali Linux e Metasploitable 2)" src="https://github.com/user-attachments/assets/d882532c-f834-4095-a3da-55a9787d8277" />


### 2. Configuração da rede

Foi configurada uma rede do tipo **Host-Only Adapter** no VirtualBox para permitir a comunicação entre as máquinas virtuais em um ambiente isolado.

Também foi habilitada a opção de conexão do cabo de rede virtual nas configurações das máquinas.

<img width="1117" height="637" alt="02  Configuração de rede Host-Only" src="https://github.com/user-attachments/assets/e03f2450-e173-415a-a77d-32da97712143" />




### 3. Primeiro acesso ao Metasploitable 2

Após resolver um problema inicial relacionado à inicialização da máquina virtual, foi possível iniciar o Metasploitable 2 e realizar o login com as **credenciais padrão** do ambiente teste:

- **Usuário:** `msfadmin`
- **Senha:** `msfadmin`

  <img width="758" height="442" alt="03  metasploitable-login" src="https://github.com/user-attachments/assets/39c56849-96ce-4247-a212-29f9b862bd42" />


### 4. Teste de conectividade entre as máquinas

Foi identificado o endereço IP do Metasploitable 2:

`192.168.56.101`

No Kali Linux, foi executado o seguinte comando:

```bash
ping -c 4 192.168.56.101
```

O teste retornou respostas, confirmando a comunicação entre as duas máquinas virtuais.

<img width="558" height="238" alt="04  Teste de conectividade kali e mestasploitable" src="https://github.com/user-attachments/assets/5461aef4-3138-4b14-8168-b4c6ebd90337" />


### 5. Verificação da ferramenta Medusa

No Kali Linux, foi executado:

```bash
medusa -h
```

O comando apresentou a tela de ajuda da ferramenta, confirmando que o Medusa está instalado e disponível para utilização.

<img width="645" height="473" alt="05   Verificação do Medusa" src="https://github.com/user-attachments/assets/c2d13b3e-35bb-4533-8314-0fcbda76daf0" />

## FTP
Nesta etapa, foi utilizado o serviço **FTP (File Transfer Protocol)**, disponibilizado no Metasploitable 2, para realizar testes de autenticação e simular tentativas controladas de força bruta utilizando a ferramenta Medusa.

### 6. Verificação do serviço FTP

Foi realizada uma verificação a partir do Kali Linux, utilizando a ferramenta Nmap para identificar se o serviço FTP estava ativo no Metasploitable 2 e qual versão estava em execução.

**Comando utilizado:**

```bash
nmap -sV -p 21 192.168.56.101
```

**Resultado obtido:**

- Host identificado como ativo.
- Porta 21/tcp identificada como aberta.
- Serviço FTP em execução.
- Versão identificada: vsftpd 2.3.4.
- Sistema identificado: Unix.

A verificação confirmou que o serviço FTP está disponível no ambiente de laboratório, permitindo dar continuidade aos testes de autenticação.

<img width="632" height="241" alt="06  Verificar se o FTP está ativo" src="https://github.com/user-attachments/assets/9f47db09-a8ed-4008-b547-fed1832ff889" />



### 7. Teste de conexão FTP manual

Após confirmar que o serviço FTP estava ativo, foi realizado um teste de conexão a partir do Kali Linux com o objetivo de verificar se o servidor aceitava conexões e autenticações.

**Comando utilizado:**

```bash
ftp 192.168.56.101
```

Durante a conexão, foram utilizadas as **credenciais padrão** do Metasploitable 2:

- **Usuário:** `msfadmin`
- **Senha:** `msfadmin`

**Resultado obtido:**

A autenticação foi realizada com sucesso, e o servidor retornou a mensagem `230 Login successful`, confirmando que as credenciais foram aceitas.

Esse teste demonstrou que o serviço FTP está acessível e permite autenticação com as credenciais utilizadas.

<img width="651" height="208" alt="07  Teste da conexão FTP (manualmente)" src="https://github.com/user-attachments/assets/1fc84bb3-1920-4450-8902-766f8b16e2e3" />





### 8. Criação da wordlist

Após confirmar o funcionamento do serviço FTP, foi criada uma pequena wordlist no Kali Linux para utilizar nos testes controlados de autenticação.

Primeiramente, foi criada uma pasta para organizar os arquivos do laboratório:

**Comando utilizado:**

```bash
mkdir -p ~/laboratorio-ftp
```

Em seguida, foi criado o arquivo `senhas.txt` utilizando o editor Nano:

```bash
nano ~/laboratorio-ftp/senhas.txt
```

Foram adicionadas cinco senhas fictícias, cada uma em uma linha, para compor a lista de testes.

**Verificação do arquivo:**

Para conferir se as informações foram salvas corretamente, foi utilizado o comando:

```bash
cat ~/laboratorio-ftp/senhas.txt
```

**Resultado obtido:**

O arquivo foi criado com sucesso e seu conteúdo foi exibido no terminal, confirmando que a wordlist está pronta para ser utilizada no ambiente de laboratório.

<img width="617" height="220" alt="08  Criacao de  uma wordlist para o teste FTP" src="https://github.com/user-attachments/assets/459a8c19-9281-4443-b28e-5d8a2c2d3cb7" />






### 9. Simulação de força bruta FTP com Medusa

Após preparar a wordlist, foi realizada uma simulação controlada de força bruta no serviço FTP do Metasploitable 2, utilizando a ferramenta Medusa a partir do Kali Linux.

**Comando utilizado:**

```bash
medusa -h 192.168.56.101 -u msfadmin -P ~/laboratorio-ftp/senhas.txt -M ftp -t 1 -f
```

**Parâmetros utilizados:**

- `-h`: endereço IP do Metasploitable 2.
- `-u`: usuário utilizado no teste.
- `-P`: caminho do arquivo de senhas.
- `-M ftp`: módulo responsável pela autenticação FTP.
- `-t 1`: execução com uma thread por vez.
- `-f`: interrompe as tentativas após encontrar uma credencial válida.

**Resultado obtido:**

O Medusa realizou seis tentativas de autenticação e identificou uma combinação válida na última tentativa.

A ferramenta apresentou a mensagem `ACCOUNT FOUND`, indicando que encontrou credenciais aceitas pelo serviço FTP.

**Credencial identificada no laboratório:**

- **Usuário:** `msfadmin`
- **Senha:** `msfadmin`

O resultado demonstrou, na prática, como uma wordlist pode ser utilizada em tentativas automatizadas de autenticação quando um serviço permite esse tipo de teste.

<img width="646" height="398" alt="09  Simulação de força bruta FTP com Medusa" src="https://github.com/user-attachments/assets/1243842b-ca32-453c-b3af-f4147ec40d48" />


## DVWA
Testes de autenticação em formulário web. Nesta etapa, foi utilizado o Damn Vulnerable Web Application, uma aplicação web intencionalmente vulnerável, disponibilizada no Metasploitable 2.

### 1. Inicialização do DVWA 

O acesso à aplicação foi realizado por meio do navegador Firefox, no Kali Linux, utilizando o endereço:

http://192.168.56.101/dvwa

<img width="493" height="461" alt="10  DVWA inicialização" src="https://github.com/user-attachments/assets/b6f07c16-2e0a-49b7-991b-601deb6627ce" />




### 2. Preparação das wordlists

Para realizar os testes de autenticação no formulário web do DVWA, foram criadas duas wordlists no Kali Linux: uma contendo possíveis nomes de usuário e outra contendo possíveis senhas.

**Criação do diretório:**

```bash
mkdir -p ~/laboratorio-dvwa
```

**Criação da wordlist de usuários:**

```bash
nano ~/laboratorio-dvwa/users.txt
```

O arquivo foi preenchido com possíveis nomes de usuário para o ambiente de teste.

<img width="367" height="183" alt="12  Criação da wordlist de usuários" src="https://github.com/user-attachments/assets/b26c8dd1-215f-47c7-b719-de25f548467d" />



**Criação da wordlist de senhas:**

```bash
nano ~/laboratorio-dvwa/senhas.txt
```

O arquivo foi preenchido com possíveis senhas, incluindo a credencial padrão do DVWA (`admin` / `password`), utilizada como referência para validar o funcionamento do teste.

<img width="470" height="257" alt="11  Criação da wordlist de senhas" src="https://github.com/user-attachments/assets/a1526ef5-b3bd-45dc-9613-68a22c30ace8" />


**Verificação dos arquivos:**

```bash
cat ~/laboratorio-dvwa/users.txt
cat ~/laboratorio-dvwa/senhas.txt
```

Com as duas wordlists criadas, o ambiente ficou preparado para a próxima etapa: realizar os testes controlados de autenticação no medusa.



### 3. Teste de autenticação com Medusa (HTTP)

Foi realizada uma tentativa de testar a autenticação da tela principal do DVWA utilizando o módulo `http` da ferramenta Medusa 2.3.

**Comando utilizado:**

```bash
medusa -h 192.168.56.101 -U ~/laboratorio-dvwa/users.txt -P ~/laboratorio-dvwa/senhas.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed' -t 6
```

**Análise dos resultados:**

Durante os testes, foram identificados resultados inconsistentes, incluindo possíveis falsos positivos. A saída da ferramenta apresentou combinações como `SUCCESS`, mesmo sem a confirmação de autenticação válida na aplicação.

Ao investigar o módulo HTTP da versão 2.3, verificou-se que os parâmetros `PAGE`, `FORM` e `FAIL` utilizados no material do curso não constam entre as opções documentadas dessa instalação.

**Conclusão:**

Não foi possível validar a autenticação automatizada por meio desse comando. A incompatibilidade entre os parâmetros utilizados e o módulo HTTP instalado foi registrada como uma limitação técnica do experimento.

Os resultados foram tratados com cautela, sem considerar as combinações apresentadas como credenciais válidas.

<img width="643" height="458" alt="13  Teste de autenticação com Medusa (HTTP)" src="https://github.com/user-attachments/assets/6f72deae-07ad-4234-8367-93ba58fc44c5" />
<img width="707" height="147" alt="13  autenticacao" src="https://github.com/user-attachments/assets/a14728f0-e4cb-4486-b578-72807f3d226e" />



## SMB
Nesta etapa, foi utilizado o protocolo SMB (Server Message Block), disponibilizado pela máquina Metasploitable 2, para analisar informações compartilhadas pelo serviço de rede. A ferramenta Enum4linux foi utilizada para identificar usuários, grupos, compartilhamentos e outras informações que podem estar expostas na rede.

### 1. Enumeração do serviço SMB com Enum4linux

Nesta etapa, foi utilizada a ferramenta **Enum4linux** no Kali Linux para realizar a enumeração de informações disponibilizadas pelo serviço SMB (Server Message Block) da máquina Metasploitable 2.

O objetivo é identificar informações sobre o compartilhamento de arquivos, usuários, grupos e configurações do serviço SMB. Foi executado o seguinte comando no terminal do Kali Linux:

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

**Explicação dos parâmetros:**

- `enum4linux`: ferramenta utilizada para enumeração de informações em serviços SMB.
- `-a`: executa um conjunto de verificações de enumeração disponíveis na ferramenta.
- `192.168.56.101`: endereço IP da máquina Metasploitable 2.
- `|`: direciona a saída do primeiro comando para o próximo.
- `tee enum4_output.txt`: exibe o resultado no terminal e salva uma cópia no arquivo `enum4_output.txt`.


#### Resultado da enumeração de usuários

Durante a execução do Enum4linux, foi possível identificar diversos usuários cadastrados no sistema Metasploitable 2, incluindo `root`, `msfadmin`, `www-data`, `postgres` e `mysql`.

Cada usuário foi apresentado com seu respectivo RID (Relative Identifier), demonstrando que o serviço SMB disponibiliza informações sobre as contas existentes na máquina. O arquivo gerado permite consultar posteriormente as informações identificadas durante a enumeração, facilitando a análise e a documentação dos resultados.

<img width="382" height="726" alt="14  enumeraçao com enum4linux" src="https://github.com/user-attachments/assets/b53af386-587c-4d80-843a-756b348d7b6f" />


### 2. Criação das wordlists

Após identificar os usuários disponíveis no sistema, foram criadas duas listas para utilização nos testes de autenticação SMB: uma contendo nomes de usuários e outra contendo possíveis senhas.

**Lista de usuários:**

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
```

**Lista de senhas:**

```bash
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```

**Explicação dos comandos:**

- `echo -e`: permite interpretar caracteres especiais, como `\n`, que representa uma quebra de linha.
- `>`: cria o arquivo ou substitui seu conteúdo caso ele já exista.
- `smb_users.txt`: arquivo que armazena os nomes de usuários.
- `senhas_spray.txt`: arquivo que armazena as possíveis senhas utilizadas no teste.

As listas foram preparadas para serem utilizadas na etapa seguinte, permitindo testar combinações de usuários e senhas no serviço SMB com Medusa dentro do ambiente controlado do laboratório.

<img width="673" height="123" alt="15  Criação das wordlists SMB" src="https://github.com/user-attachments/assets/20eec093-ccfb-4715-aa71-9633684ae5c4" />


### 3. Teste de autenticação SMB com Medusa

Após a criação das wordlists, foi utilizada a ferramenta Medusa com o módulo `smbnt` para realizar testes controlados de autenticação no serviço SMB da máquina Metasploitable 2.

**Comando utilizado:**

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

**Explicação dos parâmetros:**

- `-h`: define o endereço IP do alvo.
- `-U`: informa o arquivo contendo a lista de usuários.
- `-P`: informa o arquivo contendo a lista de senhas.
- `-M smbnt`: seleciona o módulo de autenticação SMB/NTLM.
- `-t 2`: define duas tarefas paralelas por host.
- `-T 50`: define o limite de tarefas paralelas para hosts.

**Resultado obtido:**

Durante a execução, a Medusa identificou uma **combinação válida** de credenciais:

- **Usuário:** `msfadmin`
- **Senha:** `msfadmin`

A ferramenta apresentou a mensagem:

```text
ACCOUNT FOUND: [smbnt] Host: 192.168.56.101
User: msfadmin Password: msfadmin
[SUCCESS (ADMIN$ - Access Allowed)]
```

<img width="1351" height="563" alt="16 Teste de autenticação SMB com Medusa" src="https://github.com/user-attachments/assets/61e7f471-66fa-4571-9c92-6aec108da611" />


### 4. Validação das credenciais encontradas

Após a identificação das credenciais pela ferramenta Medusa, foi realizado um teste manual de autenticação no serviço SMB utilizando o usuário `msfadmin` e a senha `msfadmin`.

O objetivo foi confirmar se as credenciais identificadas durante o teste automatizado permitiam o acesso ao serviço e ao compartilhamento disponibilizado pela máquina Metasploitable 2.

**Comando utilizado:**

```bash
smbclient -L //192.168.56.101 -U msfadmin
```


<img width="858" height="400" alt="17  Teste de acesso SMB" src="https://github.com/user-attachments/assets/858b3417-403b-486c-bd7d-dd83cbb9af19" />


## Recomendações de Segurança e Medidas de Mitigação

Após a realização dos testes, foram identificadas possíveis vulnerabilidades relacionadas à autenticação e à exposição de informações nos serviços analisados. Para reduzir esses riscos, são recomendadas as seguintes medidas:

### 1. FTP

- Substituir o FTP tradicional por **SFTP ou FTPS**, utilizando criptografia na transferência de arquivos.
- Utilizar senhas fortes e individuais para cada usuário.
- Desabilitar contas padrão ou desnecessárias.
- Restringir o acesso ao serviço por meio de regras de firewall.
- Monitorar tentativas de autenticação e bloquear acessos suspeitos.

### 2. Formulário Web (DVWA)

- Implementar políticas de senhas fortes.
- Utilizar mecanismos de proteção contra tentativas excessivas de login, como limitação de requisições (*rate limiting*).
- Implementar bloqueio temporário após várias tentativas de autenticação inválidas.
- Utilizar autenticação multifator (MFA), quando possível.
- Garantir o uso de HTTPS para proteger os dados transmitidos.
- Validar corretamente as credenciais no servidor e utilizar mensagens de erro que não exponham informações desnecessárias.

### 3. SMB

- Desabilitar o protocolo SMBv1 e utilizar versões mais recentes e seguras, como SMBv3.
- Restringir o acesso às portas 139 e 445 por meio de regras de firewall.
- Desabilitar contas desnecessárias e substituir credenciais padrão.
- Utilizar senhas fortes e políticas adequadas de autenticação.
- Restringir permissões de compartilhamento, concedendo somente o acesso necessário a cada usuário.
- Limitar a enumeração de usuários e compartilhamentos para contas não autorizadas.

### 4. Considerações finais

Os testes realizados demonstraram a importância de proteger os serviços de rede e os mecanismos de autenticação contra acessos não autorizados. O uso de senhas fracas ou padrão, a exposição de informações sobre usuários e a ausência de controles contra tentativas repetidas de login podem aumentar os riscos de comprometimento de um sistema.

A aplicação das medidas de mitigação apresentadas contribui para fortalecer a segurança dos serviços FTP, HTTP e SMB, reduzindo a possibilidade de ataques de força bruta e acessos indevidos.




