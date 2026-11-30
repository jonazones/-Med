# Monitor de Temperatura da Sala de Servidores

## Objetivo

Este projeto simula um monitor de temperatura para uma sala de servidores utilizando Arduino. O sistema lê a temperatura ambiente por meio de um sensor e indica a faixa de temperatura com três LEDs: verde, amarelo e vermelho. A temperatura também é enviada ao Monitor Serial para acompanhamento.

## Funcionamento

O programa verifica a temperatura medida e aciona um dos LEDs conforme as faixas abaixo:

- **Abaixo de 28 °C:** LED verde — temperatura dentro da faixa normal.
- **De 28 °C até abaixo de 32 °C:** LED amarelo — temperatura de atenção.
- **A partir de 32 °C:** LED vermelho — temperatura crítica.

A leitura da temperatura é exibida no Monitor Serial, permitindo observar os valores durante a simulação.

## Componentes utilizados

- Arduino Uno
- Sensor de temperatura NTC utilizado na simulação
- LED verde
- LED amarelo
- LED vermelho
- 3 resistores de 220 Ω
- Protoboard e fios jumper

## Ligações

- LED verde conectado ao pino digital 8, em série com um resistor de 220 Ω.
- LED amarelo conectado ao pino digital 9, em série com um resistor de 220 Ω.
- LED vermelho conectado ao pino digital 10, em série com um resistor de 220 Ω.
- Sensor NTC conectado à entrada analógica A0, conforme a montagem da simulação.

Cada LED possui um resistor em série para limitar a corrente. O circuito e as ligações podem ser consultados na imagem `circuito.png`.

## Observação sobre o sensor

O enunciado original da atividade especifica o sensor TMP36. Nesta versão da simulação, foi utilizado um sensor NTC disponível no ambiente de simulação. Por isso, o código de leitura de temperatura corresponde ao NTC e não deve ser considerado intercambiável com o código de um TMP36 sem adaptação.

## Arquivos do projeto

- `README.md`: apresentação do projeto e link para a simulação.
- `descricao-do-projeto.md`: descrição detalhada do funcionamento.
- `circuito.png`: captura de tela do circuito montado.
- `codigo.ino`: código Arduino utilizado na simulação.
- `testes/`: resultados dos testes e capturas de tela.
