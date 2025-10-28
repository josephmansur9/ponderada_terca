# LINK DO VIDEO: [link do video](https://youtube.com/shorts/rCs7JU7oi6o)



```C++
int vermelho = 10;
int amarelo = 9;
int verde = 8;

int *ledAtual;
```

Essa parte define cada led como uma porta no arduino, e depois cria a variavel ledAtual, eles tem que ser int porque o código deles usa int


```C++

void setup() {
  pinMode(vermelho, OUTPUT);
  pinMode(amarelo, OUTPUT);
  pinMode(verde, OUTPUT);
}

```

função que executa uma vez, que fala que essas entradas, (vermelho sendo a porta 10...) vão enviar sinais de tensão que seria o OUTPUT.

```C++

void loop() {
  ledAtual = &verde;
  digitalWrite(*ledAtual, HIGH);
  delay(4000);
  digitalWrite(*ledAtual, LOW);
  
  ledAtual = &amarelo;
  digitalWrite(*ledAtual, HIGH);
  delay(2000);
  digitalWrite(*ledAtual, LOW);
  
  ledAtual = &vermelho;
  digitalWrite(*ledAtual, HIGH);
  delay(6000);
  digitalWrite(*ledAtual, LOW);
}
```

esse loop vai no comeco definir qual vai ser o ledAtual, no primeiro caso o verde, depois o digitalWrite vai pegar esse led definido antes e ligar com o HIGH, depois colocar um delay para ele desligar.  Depois é só mudar o ledAtual para o próximo que voce quer ligar e a lógica fica a mesma.



Tabela de especificações:
---
| **Componente**                 | **Quantidade** | **Descrição / Especificação Técnica**                                  | **Função no Circuito**                                        |
| ------------------------------ | -------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------- |
| **Arduino UNO**                | 1              | Microcontrolador ATmega328P, 5V, 14 pinos digitais, 6 pinos analógicos | Controlar a lógica do semáforo e acionar os LEDs              |
| **LED Vermelho**               | 1              | Tensão direta (Vf): ~2.0V, Corrente: 20 mA                             | ligar e desligar                                  |
| **LED Amarelo**                | 1              | Tensão direta (Vf): ~2.0V, Corrente: 20 mA                             | ligar e desligar                             |
| **LED Verde**                  | 1              | Tensão direta (Vf): ~2.1V, Corrente: 20 mA                             | ligar e desligar                                |
| **Resistor**                   | 3              | 220 Ω a 330 Ω (1/4 W)                                                  | Limitar a corrente que passa pelos LEDs, evitando que queimem |
| **Jumpers (fios macho-macho, e macho-femea)** | ~6             | Cabos condutores                                              | Fazer as conexões entre Arduino, resistores e LEDs            |
| **Protoboard**                 | 1              | 400 (não contei) pontos                                                | Facilitar as conexões             |
