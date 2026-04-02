# Super Trunfo: Países e Cidades 🌍

Este projeto é um simulador do jogo **Super Trunfo** desenvolvido em linguagem C. O programa permite cadastrar duas cartas representando cidades, calcular seus atributos técnicos e realizar uma comparação baseada em dois critérios escolhidos pelo usuário para determinar a carta vencedora.

---

## 📋 Descrição do Código
O script coleta dados geográficos e econômicos de duas cidades diferentes. Ele automatiza o cálculo de indicadores importantes e utiliza estruturas de controle como `switch` e `if/else` para gerenciar a lógica de comparação entre as cartas.

### Atributos Calculados
O sistema gera automaticamente:
* **Densidade Populacional:** Habitantes por $km^2$.
* **PIB per Capita:** Renda média por habitante (ajustado para a escala de bilhões).
* **Super Poder:** Uma soma ponderada de todos os atributos para definir a força total da carta.

> **Regra Especial:** Na comparação de **Densidade Populacional**, o código está programado para considerar que o menor valor vence (valor invertido na soma final).

---

## 🚀 Funcionalidades
* **Entrada de Dados:** Cadastro de Estado, Código, Nome, População, Área, PIB e Pontos Turísticos.
* **Cálculos Matemáticos:** Uso da biblioteca `math.h` para cálculos de potência.
* **Menu Interativo:** Escolha de dois atributos diferentes para realizar o duelo.
* **Lógica de Vitória:** Comparação de somas para determinar se a Carta 1 ou a Carta 2 venceu, tratando também casos de empate.

---

## 🛠️ Tecnologias Utilizadas
| Componente | Descrição |
| :--- | :--- |
| **Linguagem C** | Core do processamento e lógica. |
| **Stdio.h** | Biblioteca padrão para entrada e saída. |
| **Math.h** | Utilizada para a função `pow()` no cálculo do PIB per Capita. |
| **Operador Ternário** | Utilizado para uma tomada de decisão rápida no resultado final. |

---

## 📂 Estrutura de Atributos do Menu
Ao iniciar a comparação, o usuário pode escolher entre:
1.  **População**
2.  **Área (km²)**
3.  **PIB**
4.  **Pontos Turísticos**
5.  **Densidade Populacional** (Lógica invertida)
6.  **PIB per Capita**
7.  **Super Poder**

---

## 📝 Exemplo de Lógica Aplicada
O trecho abaixo demonstra como o código trata a inversão da densidade populacional para garantir que cidades menos povoadas tenham vantagem nesse quesito específico:

```c
// Se for densidade populacional, o valor é subtraído (invertido) na soma
soma1 = (densidade1 ? -valor1A : valor1A) + (densidade2 ? -valor1B : valor1B);
soma2 = (densidade1 ? -valor2A : valor2A) + (densidade2 ? -valor2B : valor2B);
