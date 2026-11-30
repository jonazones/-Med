# Monitor de Temperatura da Sala de Servidores

Projeto de IoT com Arduino para monitorar a temperatura e indicar visualmente o estado do ambiente por meio de LEDs.

## Simulação

**Link público da simulação:** https://wokwi.com/projects/482073467647118337

## Circuito

![Circuito do monitor de temperatura](asset/circuito.png)

A imagem acima mostra a montagem do circuito utilizada no projeto.

## Faixas de temperatura

| Temperatura | Indicador | Significado |
|---|---|---|
| Abaixo de 28 °C | LED verde (D8) | Normal |
| De 28 °C até abaixo de 32 °C | LED amarelo (D9) | Atenção |
| 32 °C ou mais | LED vermelho (D10) | Crítica |

A temperatura medida também é apresentada no Monitor Serial.

## Componentes

- Arduino Uno
- Sensor NTC
- 3 LEDs: verde, amarelo e vermelho
- 3 resistores de 220 Ω
- Protoboard e fios jumper

## Código

O código-fonte está no arquivo [`codigo.ino`](codigo.ino).

## Testes

Os testes e suas capturas de tela estão na pasta [`testes/`](testes/). Registre os valores de temperatura utilizados, o LED que acendeu e se o resultado foi aprovado.

## Descrição completa

Consulte [`descricao-do-projeto.md`](descricao-do-projeto.md) para conhecer o objetivo, o funcionamento e as ligações do circuito.

## Observação

A atividade original solicita um TMP36. A versão simulada deste repositório utiliza um sensor NTC disponível no Wokwi. Caso a entrega exija especificamente o TMP36, será necessário adaptar o circuito e o código para esse sensor.
