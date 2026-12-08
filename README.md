# Laboratório de Testes de Força Bruta com Kali Linux e Medusa

### 1. Preparação do ambiente virtual

Foi utilizado o **Oracle VM VirtualBox** para criar e configurar duas máquinas virtuais que serão utilizadas no laboratório:

- **Kali Linux:** sistema operacional utilizado para executar as ferramentas de análise e os testes de segurança.
- **Metasploitable 2:** máquina virtual vulnerável utilizada como ambiente de testes.

As duas máquinas virtuais foram armazenadas em um HD externo para economizar espaço no armazenamento interno SSD do computador.

<img width="1911" height="1012" alt="01  VMs criadas no VirtualBox (Kali Linux e Metasploitable 2)" src="https://github.com/user-attachments/assets/d882532c-f834-4095-a3da-55a9787d8277" />


### 2. Configuração da rede

Foi configurada uma rede do tipo **Host-Only Adapter** no VirtualBox para permitir a comunicação entre as máquinas virtuais em um ambiente isolado.

Também foi habilitada a opção de conexão do cabo de rede virtual nas configurações das máquinas.

### 3. Primeiro acesso ao Metasploitable 2

Após resolver um problema inicial relacionado à inicialização da máquina virtual, foi possível iniciar o Metasploitable 2 e realizar o login com as credenciais padrão do ambiente:

- **Usuário:** `msfadmin`
- **Senha:** `msfadmin`

### 4. Teste de conectividade entre as máquinas

Foi identificado o endereço IP do Metasploitable 2:

`192.168.56.101`

No Kali Linux, foi executado o seguinte comando:

```bash
ping -c 4 192.168.56.101
```

O teste retornou respostas, confirmando a comunicação entre as duas máquinas virtuais.

### 5. Verificação da ferramenta Medusa

No Kali Linux, foi executado:

```bash
medusa -h
```

O comando apresentou a tela de ajuda da ferramenta, confirmando que o Medusa está instalado e disponível para utilização.

## Próximas etapas

- Identificar e verificar os serviços disponíveis no Metasploitable 2.
- Realizar uma simulação controlada de força bruta no serviço FTP.
- Configurar e testar o ambiente DVWA para estudar tentativas automatizadas em formulários web.
- Explorar o serviço SMB e documentar um cenário controlado de password spraying.
- Registrar os comandos, resultados e aprendizados de cada atividade.
- Apresentar recomendações de segurança e medidas de mitigação para cada cenário.

## Objetivo do projeto

Compreender, na prática, como funcionam tentativas de autenticação por força bruta e password spraying, utilizando ambientes vulneráveis e ferramentas de segurança em laboratório isolado.

Além de executar os testes, o objetivo é compreender os riscos envolvidos e estudar formas de prevenção, como políticas de senhas fortes, limitação de tentativas de login, monitoramento de autenticações e bloqueio de acessos suspeitos.
