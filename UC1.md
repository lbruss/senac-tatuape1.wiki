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

 Elétrica Básica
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

### Triângulo da Potência (2º Triângulo)
<img width="587" height="568" alt="2ºTriangulo de Ohm" src="https://github.com/user-attachments/assets/3ff826b9-f44a-4813-b9e5-052ffd8d24fe" />

---

Simulação Tinkercad 01

<img width="1058" height="616" alt="simulacaotinkercad01" src="https://github.com/user-attachments/assets/542c7c66-530d-4c62-8b8b-195b045f6826" />

---

Anotações lousa

[anotacoeseletricabasica02lousa.pdf](https://github.com/user-attachments/files/22519888/anotacoeseletricabasica02lousa.pdf)

---

# Git GitHub Básico

# Teoria de Hardware
