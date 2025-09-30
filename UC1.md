# Eletrônica Básica Arduino
O que é Arduino?

Arduino é uma plataforma de prototipagem eletrônica **open source**, baseada em hardware e software fáceis de usar.  
Com ela, é possível criar projetos interativos que envolvem sensores, atuadores e programação.

A placa Arduino possui um **microcontrolador** (ex: ATmega328), que pode ser programado via **USB** usando a linguagem **C/C++** através da **IDE Arduino**.

Principais áreas de uso:
- Automação
- Robótica
- IoT (Internet das Coisas)
- Sistemas embarcados
- Educação

---

 Boas Práticas com Comentários

 Explique o "porquê" do código, não apenas o "como"
 Seja claro e objetivo
 Mantenha os comentários atualizados

 Evite excesso de comentários óbvios (x = 1; // x é igual a 1)
 Comentários confusos ou desatualizados atrapalham mais do que ajudam

---

 Projeto: Pisca LED com Arduino

Descrição:
Programa que acende um LED no pino digital 13.
Ideal para iniciantes entenderem saídas digitais.

 Comando pinMode
pinMode(13, OUTPUT);

- Função: Configura o pino 13 como saída.
- Uso: Necessário para controlar LEDs, motores, relés etc.

---

 Comando digitalWrite
digitalWrite(13, HIGH);

- Função: Envia nível alto (5V) ao pino 13, acendendo o LED.
- Parâmetros:

13 → número do pino

HIGH → nível lógico alto (5V ou 1 binário)

---

 Dicas Importantes
Sempre termine comandos com ";"

setup() roda uma vez no início

loop() roda continuamente

 Para desligar o LED:

digitalWrite(13, LOW);
// LOW = 0V → LED apagado

***Atenção: o correto é HIGH e LOW (não “HIGHT”).***

---

 Código para LED Piscar

void setup() {

  pinMode(13, OUTPUT); // configura pino 13 como saída
  
}

void loop() {

  digitalWrite(13, HIGH);
// acende LED

  delay(1000);
// espera 1 segundo (1000 ms)

  digitalWrite(13, LOW);
// apaga LED

  delay(1000);        // espera 1 segundo
  
}

---

 Sobre o delay

1000 ms = 1 segundo

Para piscar mais rápido → diminuir valor do delay

delay(500) = 0,5 segundos

delay(100) = 0,1 segundos

---

 Esquema do Circuito
Exemplo de ligação do LED no pino 13:

[Arduino UNO]
   |--- (pino 13) ---|>---[LED]---[Resistor 220Ω]---GND

---

Resumo:

pinMode → define entrada/saída

digitalWrite → envia nível lógico

delay → pausa execução

setup → executa 1x

loop → executa repetidamente

***Tudo isso é feito na Linguagem C***

---

 Guia Completo do Multímetro

O **multímetro** é uma ferramenta eletrônica versátil, usada para medir grandezas elétricas em circuitos, como **tensão (V)**, **corrente (A)** e **resistência (Ω)**.  
Ele é essencial para testes, manutenção e diagnósticos em elétrica e eletrônica.

---

 Principais Entradas

- **COM** → borne de referência/terra (fio preto).  
- **V/mA/Ω** → entrada para medir tensão, resistência e correntes baixas (fio vermelho).  
- **10A/20A** → entrada exclusiva para correntes mais altas (varia conforme o modelo).  

---

Símbolos Mais Usados

| Símbolo | Função |
|---------|--------|
| **V⎓ (DCV)** | Tensão contínua (pilhas e baterias) |
| **V∿ (ACV)** | Tensão alternada (tomadas/rede elétrica) |
| **A⎓ (DCA)** | Corrente contínua |
| **A∿ (ACA)** | Corrente alternada |
| **Ω** | Resistência elétrica |
| ** (bip)** | Teste de continuidade |
| **→|– (diodo)** | Teste de diodos e semicondutores |

---

Medindo Tomadas (Tensão AC)

- Utilize a escala de **200V ou 600V** (nunca abaixo disso).  
- Em rede de **127V**, a leitura típica fica entre **121V e 123V**.  
- Em rede de **220V**, use a escala de **600V**.  
-  **Cuidado:** nunca encostar as pontas de prova entre si quando estiverem na tomada.  

---

 Tipos de Tensão

- **Tensão Contínua (DC):**  
  - Possui polaridade definida (+ e –).  
  - Usada em **baterias e pilhas**.  

- **Tensão Alternada (AC):**  
  - Não possui polaridade fixa.  
  - Usada em **tomadas e rede elétrica**.  

---

 Exemplos de Medição

- **Bateria 9V:** leitura próxima de **9V** (ex.: 9,69V).  
- **Pilha AA/AAA:** valor nominal de **1,5V**.  
- **Bateria da placa-mãe (CR2032):** valor de **3V**.  
  - Sempre instalar com o **lado negativo para baixo**.  
  - Colocar invertida pode **danificar o slot**.  

---

Medindo Resistência (Ω)

- Usado para resistores e cabos.  
- Se aparecer **“1” ou “OL”** → não há continuidade.  
- Se apitar no modo **bip**, há passagem de corrente → fio está bom.  

---

 Medindo Corrente (A)

- Corrente deve ser medida **em série** (o multímetro faz parte do circuito).  
- Escolha a entrada correta (**mA** ou **10A**).  
- **Nunca medir corrente direto na tomada!** Isso pode queimar o multímetro.  

---

 Cuidados de Segurança

- Ponta **preta sempre no COM**.  
- Escolher escala **acima do valor esperado**.  
- Nunca medir resistência em circuitos energizados.  
- Não deixar o multímetro em modo **corrente** ao medir **tensão**.  
- Guardar em local seco, protegido da umidade.  

---

 Guia Rápido de Escalas

| O que medir | Escala recomendada |
|-------------|---------------------|
| Tomada 127V | **200V AC** |
| Tomada 220V | **600V AC** |
| Pilha AA/AAA | **20V DC** |
| Bateria 9V | **20V DC** |
| Bateria placa-mãe 3V | **20V DC** |
| Resistores | **Ω (faixa adequada)** |
| Continuidade de cabos | **(bip)** |

---

 Observação Final

- Pilhas e baterias **com voltagem abaixo da nominal** estão descarregando.  
- Quando os valores caírem muito, é hora de **trocar ou recarregar**.  

---

 Comentários no Código Arduino

Os comentários não são executados pelo microcontrolador. Eles servem para documentar e explicar o código.

```C
/**
 * Comentário de Cabeçalho
 * Explica objetivo, autor, data, licença, etc.
 */

/*
  Comentário em Bloco
  Usado para várias linhas ou para desativar partes do código.
*/

// Comentário em Linha
// Explica instruções individuais.


 Boas Práticas

 Use comentários para explicar o "porquê" do código
 Seja claro e objetivo
 Atualize os comentários quando modificar o código

 Evite comentários óbvios demais
 Não deixe comentários desatualizados ou confusos


 Projeto: Piscar LED

Exemplo clássico para iniciantes: fazer um LED no pino 13 piscar a cada 1 segundo.

/**
 * Exemplo: Piscar LED
 * Autor: Bruss Loza
 * Objetivo: Demonstrar uso de saídas digitais
 */
 
void setup() {
  pinMode(13, OUTPUT); // define o pino 13 como saída
}

void loop() {
  digitalWrite(13, HIGH); // acende o LED
  delay(1000);            // espera 1 segundo (1000 ms)
  digitalWrite(13, LOW);  // apaga o LED
  delay(1000);            // espera 1 segundo
}

 Comandos Importantes

Comando	Função	Exemplo

pinMode(pino, OUTPUT)	Configura o pino como saída	pinMode(13, OUTPUT);
digitalWrite(pino, HIGH)	Envia 5V (liga o dispositivo)	digitalWrite(13, HIGH);
digitalWrite(pino, LOW)	Envia 0V (desliga o dispositivo)	digitalWrite(13, LOW);
delay(ms)	Pausa o programa em milissegundos	delay(1000); // 1 segundo



---

 Sobre o Delay

delay(1000) → 1 segundo

delay(500) → 0,5 segundo

delay(100) → 0,1 segundo


Quanto menor o valor, mais rápido o LED pisca.

---

 Conclusão

O projeto Pisca LED é o primeiro passo no mundo Arduino,
perfeito para aprender como controlar saídas digitais e
entender a lógica básica de programação embarcada.

---

DESAFIO DO SEMÁFORO

 → TESTE DOS LEDS - 01

/*
  Semáforo
  @author Bruss Loza
*/

void setup()
{
  pinMode(11, OUTPUT);
  pinMode(12, OUTPUT);
  pinMode(13, OUTPUT);
  
  digitalWrite(11, HIGH);
  digitalWrite(12, HIGH);
  digitalWrite(13, HIGH);
}

void loop()
{

}

---

DESAFIO CONCLUÍDO - SEMÁFORO FEITO

/*
  Semáforo
  @author Bruss Loza
*/

void setup()
{
  pinMode(13, OUTPUT);//Vermelho
  pinMode(12, OUTPUT);//Amarelo
  pinMode(11, OUTPUT);//Verde
}

void loop()
{
  digitalWrite(11, HIGH);
  delay(2000);
  digitalWrite(11,LOW);
  digitalWrite(12, HIGH);
  delay(2000);
  digitalWrite(12, LOW);
  digitalWrite(13, HIGH);
  delay(2000);
  digitalWrite(13, LOW);
}

---

DESAFIO DO CRUZAMNETO DE SEMÁFORO

 → TESTE DOS LEDS - 02

/*
  Semáforo
  @author Bruss Loza
*/

void setup()
{
  pinMode(13, OUTPUT);//Vermelho A
  pinMode(12, OUTPUT);//Amarelo A
  pinMode(11, OUTPUT);//Verde A
  
  pinMode(10, OUTPUT);//Vermelho B
  pinMode(9, OUTPUT);//Amarelo B
  pinMode(8, OUTPUT);//Verde B
  
  digitalWrite(10, HIGH);//Vermelho B
  digitalWrite(9, HIGH);//Amarelo B
  digitalWrite(8, HIGH);//Verde B
}

void loop()
{

}

---

DESAFIO CONCLUÍDO - CRUZAMENTO DE SEMÁFORO FEITO

/*
  Semáforo
  @author Bruss Loza
*/

void setup()
{
  pinMode(13, OUTPUT);//Vermelho A
  pinMode(12, OUTPUT);//Amarelo A
  pinMode(11, OUTPUT);//Verde A
  
  pinMode(10, OUTPUT);//Vermelho B
  pinMode(9, OUTPUT);//Amarelo B
  pinMode(8, OUTPUT);//Verde B
}

void loop()
{
  digitalWrite(11, HIGH);
  digitalWrite(10, HIGH);
  delay(2000);
  digitalWrite(11, LOW);
  digitalWrite(12, HIGH);
  delay(2000);
  digitalWrite(12, LOW);
  digitalWrite(13, HIGH);
  delay(3000);//Não sei se deixo assim ou eu tiro este delay
  digitalWrite(10, LOW);
  digitalWrite(8, HIGH);
  delay(2000);
  digitalWrite(8, LOW);
  digitalWrite(9, HIGH);
  delay(2000);
  digitalWrite(13, LOW);
  digitalWrite(9, LOW);
}

```

---

# Elétrica Básica
Fontes de Alimentação

As **fontes de energia** dos computadores possuem fios (cabos) de diferentes cores.  
Apesar da variação estética — alguns modelos têm todos os fios pretos —, **a função elétrica de cada fio continua a mesma**.

 Padrão de cores dos fios:

- **Amarelo → 12V**  
 Alimenta o **processador** e a **placa de vídeo**  

- **Vermelho → 5V**  
 Fornece energia para **HDs** e **módulos de memória**  

- **Laranja → 3.3V**  
 Utilizado para **HDs, SSDs, memórias e placa de vídeo**

<img width="1058" height="616" alt="image" src="https://github.com/user-attachments/assets/36f416ca-14c7-49c5-94db-c2e31aa042cc" />

---

 Fundamentos de Eletricidade e Eletrônica

Este documento traz conceitos básicos sobre **tensão, corrente, resistência e potência**, com exemplos práticos e cálculos.

---

Tomada e Corrente
- **AC = CA = Corrente Alternada**
  - Tensões comuns: **127V / 220V**
  - Exemplo: carregador de celular
    - **Entrada (Input):** 100–240V  
    - **Saída (Output):** 5.0V / 3.0A

- **DC = CC = Corrente Contínua**
  - Tensões típicas: **3,3V / 5V / 12V**  
  - Obs.: **12V é a mais importante** em eletrônica.

---

 Pico e Queda de Tensão
- **Pico de tensão:** pode queimar componentes instantaneamente.  
- **Queda de tensão:** degrada equipamentos gradualmente.

---

 Frequência
- Unidade: **Hz (Hertz)**  
- Padrões: **50Hz / 60Hz**  
- Origem: da **corrente alternada (CA).**

---

 Corrente Elétrica e Risco Humano
- O **ser humano morre pela corrente (A).**
- Máximo suportado: **0,03A (30mA).**
- Tensões elevadas também são letais.

---

 1ª Lei de Ohm
 Fórmula Básica
- **U (V) = R (Ω) × I (A)**  
  - U → Tensão (Volts)  
  - I → Corrente (Ampères)  
  - R → Resistência (Ohms)

 1º Triângulo da Lei de Ohm

<img width="660" height="571" alt="Triangulo de Ohm" src="https://github.com/user-attachments/assets/2657b1ba-6736-4250-ae60-e75a932b8c5c" />

- **Divisão:** feita na vertical.  
- **Multiplicação:** feita na horizontal.

 Exemplo
- U = 5V  
- I = 3A  
- R = U / I = 5 ÷ 3 = **1,66Ω**

**Obs.:** a corrente **nunca será maior que a tensão**. Se for igual ou maior → risco de curto-circuito.

---

 2º Triângulo: Potência 

<img width="587" height="568" alt="2ºTriangulo de Ohm" src="https://github.com/user-attachments/assets/c0333592-1e87-49f0-8821-385440737c5e" />

 Fórmula Básica
- **P (W) = U (V) × I (A)**

 Exemplo 1: Lâmpada
- P = 60W  
- U = 127V  
- I = P ÷ U = 60 ÷ 127 = **0,47A**  
- R = U ÷ I = 127 ÷ 0,47 = **270,21Ω**

 Exemplo 2: Chuveiro
- P = 5500W  
- U = 220V  
- I = P ÷ U = 5500 ÷ 220 = **25A**  
- R = U ÷ I = 220 ÷ 25 = **8,8Ω**

---

 Fonte de Alimentação (PSU)
- Exemplo: **PSU 400W (80 Plus)**
- **Potência real:** 400W  
- **Tensão de entrada (Uv):** 220V  
- **Corrente (Ia):** P ÷ U = 400 ÷ 220 = **1,81A**  
- **Resistência (R):** U ÷ I = 220 ÷ 1,81 = **121,54Ω**

---

 Cálculo de Resistor para LED
 Fórmula
- **Rled = (Vali - Vled) ÷ Iled**  
- Onde:  
  - Vali → tensão de alimentação  
  - Vled → tensão do LED (ex.: 3V para LED branco)  
  - Iled → corrente do LED (0,02A = 20mA)  
  - P = V × I

 Exemplos
1. **Vali = 5V**  
   R = (5 - 3) ÷ 0,02 = **100Ω**

2. **Vali = 12V**  
   R = (12 - 3) ÷ 0,02 = **450Ω**

3. **Vali = 127V**  
   R = (127 - 3) ÷ 0,02 = **6200Ω**

4. **Vali = 220V**  
   R = (220 - 3) ÷ 0,02 = **10850Ω**

---

 Resumo Visual
 Triângulo da 1ª Lei de Ohm

- 1º Triângulo

<img width="660" height="571" alt="1ºTriangulo de Ohm" src="https://github.com/user-attachments/assets/167601f5-b7f9-404f-85b5-745fdf7844d4" />

 Triângulo da Potência (2º Triângulo)

<img width="587" height="568" alt="2ºTriangulo de Ohm" src="https://github.com/user-attachments/assets/3ff826b9-f44a-4813-b9e5-052ffd8d24fe" />

---

Simulação Tinkercad 01

<img width="1058" height="616" alt="simulacaotinkercad01" src="https://github.com/user-attachments/assets/542c7c66-530d-4c62-8b8b-195b045f6826" />

---

Anotações lousa

[anotacoeseletricabasica02lousa.pdf](https://github.com/user-attachments/files/22519888/anotacoeseletricabasica02lousa.pdf)

---

# Git GitHub Básico
Aula 01

Objetivo da aula de hoje: 25/08/2025

01_ Técnico em Informática Tarde
a) 1200hs +- 2 anos de curso;
b) 100% Presencial
c) Seg, Ter, Qua, Qui e Sex: 
d) 13:30hs até 17:30hs - 4hs
e) 25% Faltas - 300hs - 75 dias
f) UC - Unidade Curricular: 16
	Exemplo: UC-1: 84hs 21hs - 5 dias
g) Intervalo: 15hs - 15/20m - 17:30hs
h) Refeitório / Lanchonete

UC-1: Básico de Hardware
	  Básico de Elétrica
	  Básico de Eletrônica (Arduino)
	  
	  Robson Vaamonde: Básico Elétrica / Básico Eletrônica
	  (Seg, Qua e Sex) até 05/09
	  
	  Leandro Ramos: Básico Hardware
	  (Ter e Quin)
	  
	  José de Assis: Básico Elétrica e Eletrônica (Arduino)
	  (Seg, Qua e Sex) 08/09 - 08/10

i) Turma Dividida: A=15 - B=14: - Lab18
j) Estágio: UC-1 até UC-4
	UC-4	PI - Projeto Integrador
	UC-8	PI - Projeto Integrador
	UC-16 	PI - Projeto Integrador

K) Nome da Turma: TEI-04-2025

02_ Cronograma do mês de Agosto/2025

03_ Cadastro nos Sites (Ferramentas)
a) Site do SENAC São Paulo - OK
	Site: https://www.sp.senac.br/
	Usuário / senha: 

b) Site do Github - FAZER EM CASA
	Site: https://github.com/
	Username: CUIDADO!!!!!!!

c) Github Vaamonde (Vava)
	Site: github.com/vaamonde

d) Site Tinkercad (Autodesk)
	Site: https://www.tinkercad.com/
	Criar uma conta pessoal

e) Site Netacad (Cisco)
	Site: https://www.netacad.com/
	Criar uma conta pessoal

f) IA (AI):
	#01_ https://chatgpt.com/
	Quem é Robson Vaamonde
	(dica sempre se logar)
	
	#02_ https://gemini.google.com/
	Quem é Robson Vaamonde
	(dica sempre se logar)

	#03_ https://copilot.microsoft.com/
	Quem é Robson Vaamonde
	(dica sempre se logar @senacsp.edu.br)

---

Aula 02

Objetivo da aula de hoje: 27/08/2025

18/09 - Quinta - Festa!!!!!!!!!!!
01_ Apresentação da Turma
a) Nome
b) Idade
c) Cursando/Terminou: Ensino Médio
c) Trabalha: (sim ou não)
d) Tem conhecimento em TI:
e) Qual a expectativa do curso Técnico em Informática?

02_ Apresentação da Secretaria Educacional

03_ Utilização básica do Github

---

Aula 03

Objetivo da aula de hoje: 29/08/2025

01_ Finalização do Cadastro de Email e Username
	A) QUEM JÁ FEZ O CADASTRO PODE FICAR AVONTADE PARA PARTICIPAR DO CASA ABERTA SENAC 2025

02_ Acesso e Utilização Básica do Github
	a) Criação e Personalização do Primeiro Repositório
	b) Criação do Repositório Pessoal

03_ Acesso e Utilização Básica do ChatGPT
	a) Utilizar a IA (AI) ao seu favor para criar texto, documentação e personalização nos repositórios do Github

04_ Acesso e Utilização Básica do Tinkercad
	a) Acessar a plataformar e conhecer os recursos de criação de Circuitos Elétricos e Eletrônicos

05_ Envio de toda a documentação para a o Github
	a) Enviar as documentações da aula para o respositório do curso

---

Aula 04

Objetivo da aula de hoje: 01/09/2025 - CONTINUAÇÃO CASA ABERTA

01_ Finalização do Cadastro de Email e Username - OK
	A) QUEM JÁ FEZ O CADASTRO PODE FICAR AVONTADE PARA PARTICIPAR DO CASA ABERTA SENAC 2025

02_ Cronograma do mês de Setembro 2025 - OK

03_ Criar uma conta no LinkedIn https://br.linkedin.com/

04_ Acesso e Utilização Básica do Github
	a) Criação e Personalização do Primeiro Repositório
	b) Criação do Repositório Pessoal

Vídeo01: 💻 BÁSICO do BÁSICO de Git e Github utilizando o Linux Mint 20.3 Una x64 🐧🐧
https://www.youtube.com/watch?v=JDCYyjbrJu0&t

Vídeo02: 🤩 Configuração e Integração do Git e Github com o VSCode no GNU/Linux (Linux Mint 22) e Windows 10 
https://www.youtube.com/watch?v=VBxmsmPK60s

05_ Acesso e Utilização Básica do ChatGPT
	a) Utilizar a IA (AI) ao seu favor para criar texto, documentação e personalização nos repositórios do Github

06_ Acesso e Utilização Básica do Tinkercad
	a) Acessar a plataformar e conhecer os recursos de criação de Circuitos Elétricos e Eletrônicos

07_ Envio de toda a documentação para a o Github
	a) Enviar as documentações da aula para o respositório do curso

---

Aula 05

Objetivo da aula de hoje: 03/09/2025

01_ Criar uma conta no LinkedIn (Não é OBRIGATÓRIO)
Link: https://br.linkedin.com/

03_ Acessar o Github (Criar o Repositório ESPECIAL)
	a) DESAFIO: Utilizar a IA (AI) para personalizar o seu repositório
	
04_ Acessar o Tinkercad (Conhecer a criar Circuitos Básicos)
	a) Acessar a plataformar e conhecer os recursos de criação de Circuitos Elétricos e Eletrônicos

06_ Envio da documentação para a o Github
	a) Enviar as documentações da aula para o respositório do curso, no diretório da aula criado anteriormente.

---

# Teoria de Hardware
Principais componentes do PC
- Processador (CPU)
- Placa-mãe
- Memória RAM (DDR)
- Armazenamento (SSD ou HD)
- Placa de vídeo (GPU)
- Fonte (PSU)
- Gabinete
- Air cooler
- Fan / Ventoinha
- Monitor, teclado e mouse
- Sistema operacional

---

 Processadores Intel e AMD

 Tipos (Intel e AMD)

- i3 / Ryzen 3 → entrada
- i5 / Ryzen 5 → intermediário
- i7 / Ryzen 7 → desempenho
- i9 / Ryzen 9 → trabalho pesado

 Marcas

Intel → i1 ao i14 / Ultra

- **Linha Ultra** → nova geração da Intel 

AMD → Ryzen 1000, 2000, 3000/4000, 5000, 7000/8000, 9000

**Como saber qual é melhor?** 

Intel Core i5 14400 é inferior ao i5 14600

AMD Ryzen 5 7500F é inferior ao Ryzen 5 7600

---

 Intel: Soquetes

  - **10ª e 11ª Geração** → LGA 1200  
  - **12ª, 13ª e 14ª Geração** → LGA 1700  
  - **Intel Ultra** → LGA 1851  

---

AMD: Soquetes
- **Ryzen (arquiteturas por geração):**
  - Ryzen **1000–5000** → **Soquete AM4**  
  - Ryzen **7000–9000** → **Soquete AM5**  

 Sufixos dos Processadores

 AMD
- G → gráficos integrados (ex: Ryzen 5 8600G)
- X → maior frequência (ex: Ryzen 5 5600X)
- F → sem gráficos integrados (ex: Ryzen 5 7600F)
- 3D → maior cache (ex: Ryzen 7 7800X3D)

 Intel
- F → sem gráficos integrados
- K → desbloqueado para overclock


---

 Core, Thread e GHz
- **Core (Núcleo):** o *motor* do processador → quanto mais cores, maior o poder de processamento.  
- **GHz (Frequência):** “velocidade” do núcleo → pode variar conforme a carga.  
- **Importante:** Core ≠ GHz.  

 Threads
- **Threads = Processadores lógicos.**  
- Exemplos:  
  - `4 Cores / 4 Threads` → desempenho básico.  
  - `4 Cores / 8 Threads` → mais eficiente (melhor multitarefa).  

 Diferenças Intel x AMD
- **Intel (13ª, 14ª e Ultra):** performance-cores (altos) + efficiency-cores (baixos).  
- **AMD:** multiplica cores em threads (ex.: 6C/12T).  
- **Intel Ultra (atual):** não dobra cores/threads como o AMD (ainda).  

---

 Consultando Fichas Técnicas
- **Intel:** basta pesquisar `ark (modelo)` → exemplo: `ark i7-12700K`.  
- **AMD:** pesquisar `AMD Ryzen (modelo)` → exemplo: `AMD Ryzen 7 5800X`.  
  - Diferença: a Intel disponibiliza fichas de **todas** as gerações, já a AMD não mantém informações completas dos modelos mais antigos.

---

AMD – Processadores
- **Trabalho pesado:** exige mais **núcleos, threads e GHz**.  
- **Jogos:** demanda mais **cache** → modelos com **X3D / 3D** são ideais.  

**Observação:** Nos consoles, a configuração mais comum é **8 Cores / 16 Threads**.

---

 Cache
- **L1:** dentro do núcleo (ultrarrápido, mas pequeno).  
- **L2:** “quintal” exclusivo de cada núcleo.  
- **L3:** “quintal” compartilhado entre todos os núcleos.  

---

Transistor
- Funciona como o **neurônio do processador**.  
- Antes dele, era usada a **válvula**.  
- Transistores **esquentam**, mas quanto **menores**, menos calor geram.  
- Atualmente: fabricação em **5 nm** (nanômetros).  
- **1 nm = 0,00000001 mm**.  

---

 TSMC – Taiwan
- Principal fabricante de chips do mundo.  
- Produz para **diversas empresas** (incluindo AMD, Apple, NVIDIA e outras).  

---

 TDP (Thermal Design Power)
- Representa o **consumo de energia** do processador.  
- Medido em **Watts (W)**.  
- Pode variar conforme o uso.  

EM RESUMO

 AMD – Processadores

 Uso Ideal
| Situação          | O que é mais importante?        | Exemplos/Observações |
|-------------------|---------------------------------|-----------------------|
| **Trabalho pesado** | Mais **núcleos, threads e GHz** | Renderização, edição de vídeo, multitarefas |
| **Jogos**          | Mais **cache (X3D/3D)**         | Consoles costumam ter **8C / 16T** |

---

 Cache

| Tipo  | Localização                   | Característica |
|-------|-------------------------------|----------------|
| **L1** | Dentro do núcleo              | Muito rápido, mas pequeno |
| **L2** | Exclusivo de cada núcleo      | “Quintal” individual |
| **L3** | Compartilhado entre núcleos   | “Quintal” coletivo |

---

Transistor

| Item            | Informação |
|-----------------|------------|
| Função          | “Neurônio” do processador |
| Antes dele      | Válvulas |
| Problema        | Esquenta muito |
| Solução atual   | Quanto **menor**, menos calor |
| Escala atual    | **5 nm** |
| Conversão       | **1 nm = 0,00000001 mm** |

---

 TSMC – Taiwan
- Principal fabricante mundial de chips.  
- Produz para **AMD, NVIDIA, Apple, Qualcomm** e muitas outras empresas.  

---

TDP (Thermal Design Power)

| Faixa de TDP | Consumo típico | Uso comum |
|--------------|---------------|-----------|
| **15–45 W**  | Baixo         | Notebooks ultrafinos |
| **65–95 W**  | Médio         | Desktops padrão |
| **105–170 W**| Alto          | Processadores de alto desempenho / overclock |

---

 Placa-Mãe

Soquetes AMD
- **AM4** → Ryzen 1000, 2000, 3000, 4000 e 5000  
- **AM5** → Ryzen 7000, 8000 e 9000  
  - **A (A620)** → Entrada, mais simples → Pode fazer Overclock
  - **B (B650, B840, B850)** → Intermediária  
  - **X (X670, X870)** → Topo de linha, mais recursos
 
---

Soquetes Intel
  - **H** → Entrada
  - **B** → Intermediaria
  - **Z** → Topo de Linha → Pode fazer Overclock

---
 Qualidade das Marcas
- ★★★★★ → **Asus**, **Gigabyte (Aorus)**, **MSI**, **ASRock**  
- ★★★☆☆ → **Biostar**, **Colorful**  

---

 Observações Importantes
- **ASUS Prime** → Linha de entrada, mais básica da ASUS.  
- **Placas-mãe mais caras oferecem mais recursos** (como suporte a overclock, mais slots de RAM, conectividade e fases de energia).  
- **O desempenho não muda** apenas pela placa-mãe. O que importa é **suporte ao processador e componentes**.  
- Diferenças principais estão em:
  - Qualidade de energia e durabilidade  
  - Quantidade de portas e slots (RAM, M.2, PCIe)  
  - Recursos extras (Wi-Fi, Bluetooth, USBs de alta velocidade, suporte a overclock)

---

 Recursos da Placa-Mãe

 Ventoinhas e Resfriamento
- **PWM (Pulse Width Modulation):** Controla a rotação das ventoinhas.  
  - **CPU_FAN e CPU_OPT:** Ventoinhas do processador.  
  - **CHA_FAN / SYS_FAN (2, 3...):** Ventoinhas do gabinete.  
  - **AIO_PUMP / AIRPUMP:** Conector da bomba do **Water Cooler** (funciona a 100%).  

> Caso precise de mais conexões, utilize um **HUB PWM** ou **Splitter**.

---

 Iluminação (LEDs)
- **ARGB (5V – 3 pinos):** Efeitos de cor dinâmicos (arco-íris).  
- **RGB (12V – 4 pinos):** Apenas cores fixas.  

> Ambos são usados em **Fans** e **fitas de LED**.  
> Se a placa-mãe não tiver suporte, é necessário usar uma **controladora ARGB/RGB**.  
> Também é possível expandir conexões com **HUBs ou Splitters**.

---

Diagnóstico
- **Debug LED:** Mostra erros de inicialização.  
- **Speaker:** Emite **bipes** para indicar falhas (alternativa ao Debug LED).  
- **CLRTC (Clear CMOS):** Reseta a BIOS para o padrão de fábrica.  
- **POST (Power-On Self Test):** Auto-teste executado na inicialização.  

---

 Memória e Armazenamento
- **DDR5:** Padrão mais recente de memória RAM.  
- **SATA:** Conector para HDs e SSDs SATA.  
- **M.2 (NVMe ou SATA):** Conector para SSDs de alta velocidade.  

---

 Conexões USB
| Tipo       | Característica |
|------------|----------------|
| **USB 2.0** | Entradas pretas, mais simples. |
| **USB 3.x** | Entradas azuis, mais rápidas. |
| **USB-C**   | Novo padrão reversível, compacto e moderno. |

---

 Painel Frontal
- **JFP (Front Panel):** Conectores para ligar/desligar o PC, reset, LEDs de status e HDD.  

---

 Componentes Principais
- **Chipset:** Gerencia toda a placa-mãe (*o coração do sistema*).  
- **ATX:** Padrão de tamanho e energia da placa-mãe.  
- **AAFP (Audio Header / JAUD):** Conector de áudio frontal.  

---

 Slots PCI Express
| Slot                          | Uso principal |
|-------------------------------|---------------|
| **PCIe x16**                  | Placas de vídeo (GPU). |
| **PCIe x1**                   | Placas de rede, Wi-Fi, som, etc. |
| **PCIe x4**                   | Placas de captura, SSDs via adaptadores. (Parece x16, mas entrega apenas x4 de largura.) |

---

 Áudio
- **JAUD (Audio Header):** Conector para áudio do painel frontal.  

---

Bateria CMOS
- Modelo padrão: **CR2032**.  
- Mantém configurações da BIOS (data, hora, boot).  
- **Dica:** Se o relógio do PC começar a atrasar, é sinal de que a bateria está fraca e precisa ser trocada.  

---

 A620
![Placa-Mãe MSI Pro A620M-E-Aula](https://github.com/user-attachments/assets/68254f65-f157-4e34-9887-e43a88526347)

 Recursos (A620)

1. Socket
2. VRM
3. PWM-Fans
4. RAM DDR5
5. Conector CPU
6. Debug
7. ATX
8. SATA
9. Painel Frontal
10. USB
11. USB 2.0
12. Conector Áudio
13. PCI x1 / Rede
14. Bateria
15. PCI E 16x
16. SSD NVME
17. Cha - Fan
18. Chipset

 B650
<img width="2400" height="2400" alt="b650m-tuf-asus" src="https://github.com/user-attachments/assets/66a50da6-161f-453b-96ad-7aa54860b33a" />

Recursos (B650)

<img width="2400" height="2400" alt="b650m-aula-desenhado-do-LELE" src="https://github.com/user-attachments/assets/1f739690-1213-4f23-be92-9c1514528f44" />

 X670
![placa-mae-asus-tuf-gaming-x670e-plus-aula](https://github.com/user-attachments/assets/b9320bd4-ad5c-4cf9-ab33-ed15b1328fdf)

 Recursos (X670)

1. Conector CPU
2. VRM
3. Socket
4. PWM / Fans
5. ARGB 5V 
6. Debug LED
7. ATX
8. USB-C
9. USB 3.x
10. CHA Fans
11. SATA
12. Painel Frontal
13. USB 2.0
14. Conector Áudio
15. NVME SSD
16. PCI E x16
17. PCI E x1
18. PCI E x4
19. Bateria
20. RAM
21. LED

 Placa-Branca-VRM
![Placa-Branca-VRM](https://github.com/user-attachments/assets/a03ae10b-c9b2-46f5-bf39-71073262a8ee)

 VRM (Voltage Regulator Module)
<img width="1200" height="1200" alt="image" src="https://github.com/user-attachments/assets/d27fe91d-a881-4d30-864f-b06045f9901c" />

**OBS:** Quando o VRM não dá conta de alimentar o processador, ele esquenta e o sistema desliga.
→ Esse fenômeno é chamado de throttling.
Se o VRM atingir 120 °C a 140 °C, ativa-se uma trava de segurança.
DrMOS é mais eficiente e esquenta menos.
MOSFETs são os componentes usados no VRM para regular a energia.

Resumo do VRM (Voltage Regulator Module):
**O VRM é responsável por fornecer a energia correta para o processador e memória.
Se ele não for eficiente ou estiver sobrecarregado, pode superaquecer e comprometer a estabilidade do sistema.**

---

 H810 - Intel

![placa-mae-asus-prime-h810m-a-chipset-h810-intel-lga-1851](https://github.com/user-attachments/assets/795a7cbd-210d-4ab1-a30f-dba75e63e621)

---

 B860

<img width="1000" height="1000" alt="placa-mae-msi-mag-b860-tomahawk-wifi-intel-atx-ddr5-udimm-wi-fi-7-preto-b860tomahawkwifi_1742821092_gja feitag" src="https://github.com/user-attachments/assets/a5b96041-f753-497d-b882-931a974c6056" />

---

 Z890 - Intel

![490235643-00b4b589-d06a-45ef-83fd-5eb0a013f2e0](https://github.com/user-attachments/assets/43be6241-8bf1-486c-aa97-4dc7f82933bd)

---

 MONITORES

O monitor é o periférico responsável por **exibir as imagens** geradas pela placa de vídeo.  
Sua escolha influencia diretamente na **qualidade visual**, **desempenho em jogos** e na **produtividade**.

---

Principais Especificações

- **Hz (Hertz):** quantidade de quadros por segundo exibidos.  
  - Ex.: 60Hz, 120Hz, 144Hz, 240Hz.  
  - Quanto **maior**, maior fluidez.  
  - Obs: o olho humano tem limite, mas altas taxas ainda trazem mais conforto.

- **ms (milissegundos):** tempo de resposta dos pixels.  
  - Quanto **menor**, melhor (ex.: 1ms → ideal para jogos rápidos).  
  - Importante também ter bons reflexos, não só o tempo de resposta.

- **HDR (High Dynamic Range):** melhora brilho e contraste.  
  - Monitores baratos não possuem HDR real.  
  - HDR 400 é o mínimo aceitável.  
  - Funciona melhor em **TVs** do que em monitores.

- **Resolução:** qualidade da imagem exibida.  
  - **Full HD (1080p):** bom custo-benefício (~R$ 500).  
  - **Quad HD (QHD/1440p):** maior nitidez, ideal para jogos modernos.  
  - **4K:** excelente qualidade, mas exige placa de vídeo muito potente.  

 **Dica:** em monitores muito grandes, se a resolução não acompanhar, os pixels ficam **espalhados** e a imagem perde nitidez.

---

 Tipos de Painel

- **TN (Twisted Nematic):**  
  - Barato e com menor tempo de resposta.  
  - Qualidade de cor e ângulos de visão ruins.  
  - Indicado apenas para jogos competitivos.

- **VA (Vertical Alignment):**  
  - Ótimo contraste e pretos mais profundos.  
  - Cores um pouco "lavadas".  
  - Muito usado em monitores curvos.

- **IPS (In-Plane Switching):**  
  - Cores vivas e boa fidelidade.  
  - Bons ângulos de visão.  
  - Contraste inferior ao VA.  
  - Muito usado em monitores gamers e profissionais.

- **OLED:**  
  - Cada pixel emite luz própria → pretos perfeitos e cores intensas.  
  - Melhor tecnologia em qualidade de imagem.  
  - Mais caro e com risco de **burn-in** (imagem marcada se ficar estática).  
  - Excelente para jogos e multimídia, mas menos indicado para uso fixo em escritório.

---

Tamanho e Formato

- **27 polegadas + Full HD:** a imagem perde qualidade devido à baixa densidade de pixels.  
- **32 polegadas:** pouco prático para trabalho se for Full HD, melhor em QHD/4K.  
- **UltraWide:** mais largo e baixo, ideal para produtividade e multitarefas.  
- **Monitor profissional:**  
  - Faixa de preço ~R$ 2000.  
  - Marca referência: **BenQ**.  
  - Cores calibradas para fidelidade (design, fotografia, edição).  

---

 Recomendações Práticas

- **LG UltraGear IPS, 24" Full HD, 180Hz, 1ms** → Excelente custo-benefício.  
- **LG UltraGear VA, 32" QHD, 165Hz** → Boa opção para quem quer mais tela.  
- **Marcas confiáveis:** Acer, AOC, LG, BenQ.  

 **Dica Extra:**  
- Sempre que possível, compre um **suporte para monitor**.  
- É possível **calibrar as cores** para chegar mais perto da cor real.  
- Se limitar o **FPS** nos jogos, o monitor trabalha mais estável e ajuda a evitar quedas bruscas de desempenho.

---

 Dica Final

A escolha do monitor depende do seu objetivo:  

- **Jogos competitivos:**  
  - Alta taxa de atualização (144Hz ou mais).  
  - Painel TN ou IPS.  

- **Qualidade de imagem e uso geral:**  
  - IPS ou VA.  

- **Experiência premium:**  
  - OLED, se couber no orçamento.  

---

Placas de Vídeo (GPUs)

As **placas de vídeo (GPUs)** são componentes responsáveis pelo **processamento gráfico** de imagens, vídeos e jogos.  
Possuem memória própria (**VRAM**), processador gráfico (**GPU**) e tecnologias específicas para melhorar a qualidade visual e o desempenho. 

---

 Conexão com a Placa-mãe

As GPUs usam o **PCI Express (PCIe)** para se conectar.  

- **Versões:** PCIe 1.0, 2.0, 3.0, 4.0 e 5.0.  
- **Encaixes comuns:** x4, x8 e x16 (mais usado).  
- **Compatibilidade:**  
  - Sempre **retrocompatível** (funciona em versões diferentes).  
  - O desempenho fica limitado pela **versão mais baixa**.  
  - Exemplo prático:  
  - Placa de vídeo **PCIe 3.0** em placa-mãe **2.0** → funciona, mas com **perda de desempenho**.  
  - Placa de vídeo **PCIe 3.0** em placa-mãe **4.0 ou 5.0** → funciona, mas **limitada ao 3.0**.  

---

 Principais Fabricantes

Atualmente, existem apenas **três fabricantes de GPUs dedicadas**:

- **NVIDIA GeForce**  
- **AMD Radeon**  
- **Intel Arc** (mais recente, ainda em poucas gerações)

---

 Nomenclatura dos Modelos

Os números finais do modelo indicam a categoria dentro da mesma geração:

| Final do modelo | Categoria                         | Exemplos                  |
|-----------------|-----------------------------------|---------------------------|
| **50**          | Básica (entrada, jogos leves)     | GTX 1050, RTX 3050        |
| **60**          | Intermediária (Full HD)           | GTX 1060, RTX 2060, 3060  |
| **70**          | Intermediária-avançada (até 1440p)| GTX 1070, RTX 2070, 4070  |
| **80/90**       | Topo de linha (4K, profissional)  | RTX 3080, RTX 4090        |


 Classificação

Os sufixos dos modelos indicam sua categoria:

NVIDIA (exemplo: RTX 4060, 4060 Super, 4060 Ti)

- **Super** → versão melhorada da placa normal.  
- **Ti (Titanium)** → mais potente que a Super.  
- **Super Ti** → ainda mais forte, mas rara.  
- **FE (Founders Edition):** versão de fábrica da NVIDIA (normalmente menos eficiente que modelos customizados).

 AMD (exemplo: RX 7600, RX 7600 XT, RX 7600 XTX)
- **XT** → versão melhorada.  
- **XTX** → versão ainda mais potente.

---

 Tecnologias Gráficas

 Ray Tracing
- Simula iluminação, reflexos e sombras de forma realista.  
- Melhora os gráficos, mas reduz o desempenho.  

 Upscaling Inteligente
Aumenta o FPS renderizando em menor resolução e ampliando com IA:  

| Tecnologia | Fabricante |
|------------|------------|
| **DLSS**   | NVIDIA     |
| **FSR**    | AMD        |
| **XeSS**   | Intel      |

 DLSS utiliza **Tensor Cores** exclusivos das placas NVIDIA RTX.  
 FSR e XeSS funcionam em placas diferentes, mas são menos eficientes que DLSS.

 Frame Generation
- Gera **quadros extras artificiais** usando IA.  
- Melhora fluidez visual, mas **aumenta o input lag**.  
- Recomendado usar apenas se o FPS base já for **≥ 60 FPS reais**.  
- Presente em **NVIDIA RTX Série 40 (DLSS 3)** e **AMD FSR 3/4**.  

---

 Problemas e Soluções

- **Tearing (rasgos na tela):** acontece quando a taxa de quadros da GPU e do monitor não estão sincronizadas.  
  - Soluções: **V-Sync, FreeSync (AMD)** e **G-Sync (NVIDIA)**.  

---

 Resumo Final

- **Função:** Processar gráficos e garantir desempenho em jogos e softwares.  
- **Conexão:** PCIe (retrocompatível, mas limitada pela versão mais baixa).  
- **Classificação:**  
  - 50 → básica, 60 → intermediária, 70 → avançada, 80/90 → topo.  
- **Fabricantes:** NVIDIA, AMD e Intel.  
- **Tecnologias:**  
  - **Ray Tracing** → gráficos realistas.  
  - **Upscaling (DLSS, FSR, XeSS)** → mais FPS sem perder qualidade.  
  - **Frame Generation** → quadros extras (com input lag).  
  - **Sincronização (FreeSync/G-Sync)** → evita tearing.  

---

 Comparativo de Fabricantes de GPUs

| Fabricante | Pontos Fortes  | Pontos Fracos  |
|------------|-----------------|-----------------|
| **NVIDIA GeForce** | - Melhor desempenho geral em jogos AAA   <br> - **DLSS** (Upscaling por IA, mais eficiente) <br> - **Ray Tracing** mais otimizado <br> - **G-Sync** para monitores <br> - Maior variedade de modelos e suporte em softwares profissionais | - Preço mais alto  <br> - Consumo de energia elevado em modelos topo de linha <br> - Modelos de entrada menos custo-benefício |
| **AMD Radeon** | - Melhor **custo-benefício**  <br> - **FSR** (Upscaling aberto, funciona em qualquer GPU) <br> - Boas opções em placas intermediárias <br> - Suporte a **FreeSync** (monitores mais baratos) | - Ray Tracing mais fraco que NVIDIA <br> - Menor eficiência em IA/upscaling <br> - Menor variedade de softwares otimizados |
| **Intel Arc** | - Preço competitivo  <br> - **XeSS** (Upscaling que roda em placas de outras marcas) <br> - Suporte a novas tecnologias mesmo em modelos básicos <br> - Boa evolução nas gerações recentes | - Linha ainda recente (poucas opções) <br> - Drivers menos estáveis  <br> - Desempenho abaixo de NVIDIA/AMD em jogos competitivos <br> - Menor compatibilidade com alguns softwares antigos |

---

Tecnologias de Redução de Latência

 NVIDIA Reflex
- Tecnologia da **NVIDIA**.  
- Serve para **reduzir a latência** entre o clique do jogador e a resposta na tela.  
- Muito usada em **jogos competitivos (eSports)**.  

 AMD Anti-Lag
- Equivalente ao **Reflex**, mas desenvolvido pela **AMD**.  
- Também reduz a latência, melhorando a resposta nos jogos.  

Ambas têm o mesmo objetivo: **deixar o jogo mais rápido e responsivo**.

---

 Tecnologias de Codificação e Streaming

 AV1 (AMD e NVIDIA nas gerações mais novas)
- Codec de vídeo mais moderno e eficiente.  
- Usado principalmente para **streaming e transmissões ao vivo**.  
- Vantagens:  
  - Melhor **compressão** de vídeo.  
  - Menor uso de banda de internet.  
  - Qualidade superior em comparação com H.264.  

 NVENC (NVIDIA)
- Encoder exclusivo da **NVIDIA**.  
- Faz a mesma função do AV1 (codificação de vídeo para streaming).  
- Reconhecido como **um dos melhores encoders atuais** para transmissões ao vivo, gravações e criação de conteúdo.  

 Em resumo:  
- **AV1** → novo padrão, mais eficiente.  
- **NVENC** → encoder consolidado da NVIDIA, qualidade superior em muitos cenários.

---

 Gargalo no PC (Bottleneck)

- O **gargalo** acontece quando **um componente do PC limita o desempenho** dos outros.  
- Pode ser causado por:  
  - **Placa de vídeo (GPU)**.  
  - **Processador (CPU)**.  
  - Ou até memória e armazenamento em casos específicos.  

 Equilíbrio entre CPU e GPU
- Sempre haverá algum nível de gargalo, mas ele deve ser **aceitável**.  
- **Regra prática:** usar a **placa de vídeo ao máximo** e deixar uma **folga para o processador**.  
- Em **1080p**, o **processador deve ser mais forte**, pois a placa de vídeo gera imagens mais rápido.  
- Em **4K**, a carga de trabalho é maior para a **GPU**, reduzindo o impacto do CPU.  

 Relação Resolução x Uso de CPU e GPU
- **Diminuir a resolução** → aumenta a carga no **CPU**.  
- **Aumentar a resolução** → aumenta a carga na **GPU**.  

 Em resumo:  
- **CPU** → cuida de aplicativos, arquivos, lógica de jogo e exibe informações na tela.  
- **GPU** → processa imagens e tenta entregar **maior taxa de quadros por segundo (FPS)**.  
- Alguns jogos são mais **CPU-bound** (dependem mais do processador).  
- Outros são mais **GPU-bound** (dependem mais da placa de vídeo).  

 Nível Aceitável de Gargalo
- Até **10% de uso extra no CPU** em relação à GPU é considerado **normal e aceitável**.  
- O problema é quando há um **gargalo muito grande**, que reduz drasticamente o desempenho geral do sistema.

---

 Resumo Final
- **Reflex (NVIDIA)** e **Anti-Lag (AMD)** → reduzem latência em jogos.  
- **AV1** e **NVENC** → tecnologias de **streaming e codificação de vídeo**.  
- **Gargalo** → sempre existe, mas deve ser **controlado e equilibrado**.  
- **Resolução**:  
  - Baixa (1080p) → CPU é mais exigido.  
  - Alta (1440p/4K) → GPU assume maior carga.  
- **CPU** → gerencia tarefas gerais, lógica e aplicativos.  
- **GPU** → gera gráficos e quadros por segundo (FPS).  
- Até **10% de gargalo no CPU** é aceitável.  
