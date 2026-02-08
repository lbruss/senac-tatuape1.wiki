# Protocolos de Rede

A **internet funciona como uma grande cidade**, onde cada computador é uma casa, os dados são encomendas e os protocolos são as **regras de trânsito e entrega** que garantem que tudo chegue ao destino certo.

---

## Protocolos de Comunicação

**ICMP (PING)**
- **Função:** Testar a conectividade entre máquinas.
- **Analogia:** É como bater na porta de uma casa para ver se alguém responde.
- **Uso prático:** Verificar se um computador ou servidor está acessível na rede.

---

**HTTP (HyperText Transfer Protocol)**
- **Função:** Transferir páginas da web.
- **Característica:** Não é seguro (dados vão em texto aberto).
- **Analogia:** Uma carta sem envelope — qualquer um no caminho pode ler.

---

**HTTPS (HyperText Transfer Protocol Secure)**
- **Função:** Transferir páginas da web de forma segura.
- **Característica:** Usa criptografia.
- **Analogia:** Uma carta dentro de um envelope trancado com cadeado.
- **Uso comum:** Sites de bancos, redes sociais e compras online.

---

**TCP (Transmission Control Protocol)**
- **Função:** Garantir que os dados cheguem completos e na ordem correta.
- **Analogia:** Uma entrega com recibo — se algo faltar, ele pede novamente.
- **Uso comum:** Sites, e-mails e downloads.

---

**UDP (User Datagram Protocol)**
- **Função:** Enviar dados rapidamente, sem garantir entrega.
- **Analogia:** Uma conversa ao vivo — se perder uma palavra, a conversa continua.
- **Uso comum:** Jogos online, chamadas de voz e vídeo, transmissões ao vivo.

---

**SMTP (Simple Mail Transfer Protocol)**
- **Função:** Enviar e-mails.
- **Analogia:** O carteiro que leva a carta até o correio.

---

**IMAP (Internet Message Access Protocol)**
- **Função:** Receber e sincronizar e-mails.
- **Analogia:** Acesso à sua caixa de correio em tempo real, de qualquer lugar.
- **Vantagem:** O e-mail fica salvo no servidor.

---

**POP3 (Post Office Protocol 3)**
- **Função:** Receber e-mails.
- **Analogia:** Retirar as cartas do correio e levar para casa.
- **Diferença:** Normalmente remove o e-mail do servidor após o download.

---

**DHCP (Dynamic Host Configuration Protocol)**
- **Função:** Distribuir IP automaticamente.
- **Analogia:** Um atendente que entrega senhas automaticamente para quem entra.
- **Vantagem:** Evita erros de configuração manual.

---

**DNS (Domain Name System)**
- **Função:** Converter nomes de sites em endereços IP (e vice-versa).
- **Analogia:** Uma agenda telefônica da internet.
- **Exemplo:** `google.com → 142.250.x.x`

---

**TFTP (Trivial File Transfer Protocol)**
- **Função:** Transferência simples de arquivos.
- **Analogia:** Passar um arquivo rápido, sem confirmação.
- **Uso comum:** Equipamentos de rede e boot remoto.

---

**NTP (Network Time Protocol)**
- **Função:** Sincronizar o horário dos computadores.
- **Analogia:** Um relógio oficial que todos usam como referência.
- **Importância:** Logs, segurança e sistemas dependem do horário correto.

---

**SSH (Secure Shell)**
- **Função:** Acesso remoto seguro a outro computador.
- **Analogia:** Entrar em uma casa com chave e alarme.
- **Uso comum:** Administração de servidores.

---

## Endereçamento IP (Fixo, dinâmico e conflitos)

**IP Fixo (Estático)**
- Configurado manualmente.
- Não muda.
- **Analogia:** Endereço fixo de uma casa.

---

**IP Dinâmico**
- Configurado automaticamente pelo DHCP.
- Pode mudar.
- **Analogia:** Um quarto de hotel — o número pode mudar a cada estadia.

---

**Conflito de IP**
- Ocorre quando dois dispositivos usam o mesmo IP.
- **Resultado:** Falha de comunicação na rede.
- **Analogia:** Duas casas com o mesmo endereço — a encomenda se perde.

---

## Portas e Protocolos

| Protocolo           | Porta | Tipo |
|--------------------|-------|------|
| HTTP               | 80    | TCP  |
| HTTPS              | 443   | TCP  |
| SMTP               | 25    | TCP  |
| IMAP               | 143   | TCP  |
| POP3               | 110   | TCP  |
| TFTP               | 69    | UDP  |
| DNS                | 53    | UDP/TCP |
| SSH                | 22    | TCP  |

> **Observação:** UDP é usado quando velocidade é prioridade; TCP quando confiabilidade é essencial.

---

## Modelo OSI (7 Camadas)

O modelo OSI divide a comunicação de rede em **camadas**, como uma linha de produção:

1. **Física** — Cabos, Wi-Fi, sinais elétricos  
2. **Enlace** — Ethernet, MAC Address  
3. **Rede** — IP, ICMP, Ping  
4. **Transporte** — TCP, UDP  
5. **Sessão** — Logon, sessões ativas  
6. **Apresentação** — Criptografia, imagens, textos  
7. **Aplicação** — HTTP, HTTPS, DNS, SMTP  

**Atuação mais comum:** Camadas **3 (Rede)**, **4 (Transporte)** e **7 (Aplicação)**.

---

**Dica Prática de Diagnóstico**

> **Sempre faça um PING primeiro.**

- Se **não responde**, o problema pode estar nas camadas 1, 2 ou 3.
- Se **responde**, o problema provavelmente está nas camadas superiores.

**Analogia:** Antes de consertar o computador, veja se ele está ligado na tomada.

---

Conclusão

Os protocolos são as **regras que mantêm a internet organizada**, garantindo que dados cheguem rápido, seguros e ao destino certo. Entender isso facilita muito a identificação de problemas e o uso correto das redes.

---

# Explicação dos Comandos Cisco (CLI)

Esses comandos são usados para **configurar um roteador Cisco**, normalmente no **Cisco Packet Tracer** ou em um **roteador Cisco real** via **CLI (Command Line Interface)**.  
Abaixo está a explicação **clara, direta e simples**, linha por linha.

---

## Início do Roteador

```
Would you like to enter the initial configuration dialog? [yes/no]: no
```
- O roteador pergunta se você quer usar o assistente automático.

- Ao responder no, você escolhe configurar tudo manualmente.

---

```
Press RETURN to get started!
```
- Apenas pede para pressionar Enter para começar.

---

## Modos do Roteador (Importante)

| ***Modo***           | ***Exemplo***          | ***Função*** |
|----------------------|------------------------|----------|
| Usuário              | Router>                | Acesso limitado |
| Privilegiado         | Router#                | Acesso administrativo |
| Configuração global  | Router(config) #       | Configurar o roteador |
| Linha                | Router(Config-line) #  | Console ou acesso remoto |
| Interface            | Router(config-if) #    | Porta de rede |

---

## Entrando no Modo Administrador

```
Router>enable
```

- Entra no modo privilegiado (admin).

```
Router#
```

---

## Entrando no Modo de Configuração

```
Router#configure terminal
```
- Permite alterar configurações do roteador.

```
Router(config)#
```

---

## Criando Usuário Administrador

```
Router(config)#username (nome qualquer) privilege 15 secret (senha qualquer)
```
- Cria o usuário com nome qualquer
- privilege 15 → nível máximo (administrador)
- secret → senha criptografada

---

## Configurando Acesso pelo Console

```
Router(config)#line console 0

```
- Entra na configuração do console físico.
```
Router(config-line)#login local
```
- Usa os usuários locais para login.

```
Router(config-line)#exit
```
- Sai da configuração da linha.

```
Router(config)#exit
```
- Sai da configuração global.

---

## Salvando a Configuração
```
Router#write memory
```
- Salva as configurações na memória permanente (NVRAM).
- Sem isso, tudo se perde ao desligar o roteador.

---

## Login com Usuário Criado

```
User Access Verification
Username: cliente
Password:
```
- Login usando o usuário configurado.

---

## Mudando o Nome do Roteador
```
Router(config)#hostname (Qualquer nome)
```

- Altera o nome do roteador.
- Facilita a identificação na rede.

---

## Configurando Interface de Rede
```
ROperadora(config)#interface gigabitEthernet 0/0
```
- Entra na configuração da porta física.

```
ROperadora(config-if)#ip address 192.168.0.2 255.255.255.0
```
- Define o IP do roteador.
- Esse IP será o gateway da rede.

```
ROperadora(config-if)#no shutdown
```
- Liga a interface (por padrão vem desligada).

```
Interface GigabitEthernet0/0, changed state to up
```
- Confirma que a porta está ativa.

---

## Configurando DHCP

**Excluindo IP do Roteador**
```
ROperadora(config)#ip dhcp excluded-address 192.168.0.2
```
- Impede que o DHCP entregue o IP do roteador.

---

**Criando Pool DHCP**
```
ROperadora(config)#ip dhcp pool (Qualquer nome)
```
- Cria um pool DHCP com o nome que quiser.

```
ROperadora(dhcp-config)#network 192.168.0.0 255.255.255.0
```
- Define a rede que receberá IP automaticamente.

```
ROperadora(dhcp-config)#default-router 192.168.0.2
```
- Define o gateway padrão dos clientes.

```
ROperadora(dhcp-config)#dns-server 8.8.8.8
```
- Define o servidor DNS.
- 8.8.8.8 → DNS público do Google.

---

## Resumo Geral

Esse conjunto de comandos:

- Cria usuário administrador

- Protege o acesso ao roteador

- Configura IP na interface

- Liga a porta de rede

- Ativa o DHCP

- Distribui IP automaticamente

- Define gateway e DNS

**O roteador está pronto para funcionar como gateway e servidor DHCP da rede.**



# Exemplo
```
Would you like to enter the initial configuration dialog? [yes/no]: no
Press RETURN to get started!

Router>
Router>enable
Router#configure terminal
Enter configuration commands, one per lin. End with CNTL/Z
Router(config) #username cliente privilege 15 secret 123456
Router(config) #line console 0
Router(config-line) #login local
Router(config-line) #exit
Router(config) #exit
Router#write memory
Router#exit

Router con0 is now available

Press RETURN to get started

User Access Verification

Username: cliente
Password: 

Router#configure terminal
Enter configuration commands, one per lin. End with CNTL/Z
Router(config) #hostname ROperadora
ROperadora(config) #interface gigabitEthernet 0/0
ROperadora(config-if) #ip address 192.168.0.2 255.255.255.0
ROperadora(config-if) #no shutdown

ROperadora(config-if) #
LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up

LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up

ROperadora(config-if) #exit
ROperadora(config) #ip dhcp excluded-address 192.168.0.2
ROperadora(config) #ip dhcp pool operadora
ROperadora(dhcp-config) #network 192.168.0.0 255.255.255.0
ROperadora(dhcp-config) #default-router 192.168.0.2
ROperadora(dhcp-config) #dns-server 8.8.8.8
ROperadora(dhcp-config) #
```

---

# IPv4 e Comunicação em Rede Local

## IPv4 — Conceito Básico

O **IPv4 (Internet Protocol versão 4)** é o protocolo responsável por identificar dispositivos em uma rede por meio de endereços numéricos.

- Suporta **aproximadamente 4,3 bilhões de endereços IP**.
- Ainda é **muito utilizado**, especialmente em **redes locais (LAN)**.
- Amplamente compatível com sistemas como **Windows 10 e Windows 11**.

**Analogia:**  
O IPv4 funciona como o **número de uma casa**. Sem ele, não é possível entregar cartas (dados) corretamente.

---

## Rede Local com Cabo Cross Over

Uma rede simples pode ser criada ligando **dois computadores diretamente** usando um **cabo cross over**.

- Esse tipo de cabo cruza os sinais de envio e recebimento.
- Ideal para conexão direta sem roteador ou switch.

**Analogia:**  
É como ligar dois telefones diretamente por um fio, sem precisar de uma central.

---

## Configurando IPv4 Manualmente no Windows

### Acessar as Configurações de Rede
- Na **barra de tarefas**, clique em **“Exibir conexões de rede”**.
- Localize **Ethernet**.
- Clique com o **botão direito** → **Propriedades**.

---

### Configurar o IPv4
- Selecione **Protocolo IP versão 4 (IPv4)**.
- Clique em **Propriedades**.
- Marque **“Usar o seguinte endereço IP”**.

Preencha da seguinte forma:
- **Endereço IP:** `192.168.0.X`  
  (onde **X** pode ser qualquer número entre **1 e 254**, desde que não se repita)
- **Máscara de sub-rede:** clique no campo → será preenchida automaticamente (`255.255.255.0`)
- **Gateway:** pode ficar em branco (não há roteador)

Clique em **OK**.

**Analogia:**  
Você está dizendo manualmente qual será o número da sua casa na rua.

---

### Desativar o IPv6 (opcional para este cenário)
- Na mesma lista, localize **Protocolo IP versão 6 (IPv6)**.
- **Desmarque** a opção.
- Clique em **Fechar**.

> Isso evita conflitos em redes simples e facilita os testes.

---

## Conectando os Computadores
- Conecte o **cabo cross over** entre os dois computadores.
- Cada computador deve ter um **IP diferente**, mas na **mesma rede**  
  Exemplo:
  - PC 1 → `192.168.0.10`
  - PC 2 → `192.168.0.20`

---

## Verificando o IP no Prompt de Comando
- Abra o **Prompt de Comando (CMD)**.
- Digite:
```
ipconfig
```

- Verifique se o IP configurado aparece corretamente.

---

### Liberando o Ping no Firewall do Windows

1. Para permitir testes de conectividade:

2. Na barra de busca, digite Windows Defender Firewall.

3. Abra e clique em Configurações avançadas.

4. Vá em Regras de Entrada.

Procure por:
**“Compartilhamento de Arquivos e Impressoras (Solicitação de Eco – ICMPv4-In)”**

5. Clique com o botão direito → Habilitar regra.

**Analogia:**
É como liberar a campainha da casa para que outras pessoas possam chamar.

---

### Testando a Comunicação (Ping)

No **Prompt de Comando**, digite:
```
ping 192.168.0.X
```
(use o IP do outro computador)

- Se houver resposta, a rede está funcionando.
- Faça o teste **nos dois computadores**.

---

### Comandos Básicos de Rede no Windows

- `ipconfig`

Exibe as informações básicas de rede (IP, máscara, gateway).

- `ipconfig /all`

Mostra informações completas:

**Endereço MAC**

**DHCP**

**DNS**

**Estado da placa de rede**

---

- `ipconfig /release`

Libera o endereço IP atual (remove o IP).

**Analogia:**

Devolver o número da casa para o atendente.

- `ipconfig /renew`

Solicita um novo endereço IP ao DHCP.

**Analogia:**

Pedir um novo número de casa automaticamente.

- `ping <endereço IP>`

Testa a comunicação entre dispositivos.

**Analogia:**

Perguntar “você está aí?” e aguardar resposta.

---

**Conclusão**

Com o IPv4 configurado corretamente, o cabo adequado e o firewall ajustado, é possível criar uma rede local simples, funcional e confiável, ideal para estudos, testes e aprendizado de redes.