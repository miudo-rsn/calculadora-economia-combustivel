# Calculadora de Economia de Combustível

Programa em **Python**, executado no terminal, que ajuda o motorista a decidir se **compensa ir até um posto mais barato**, comparando o custo do deslocamento (ida e volta) com a economia no preço do combustível.

## O problema

Um posto mais distante pode ter a gasolina mais barata, mas o trajeto também gasta combustível. O programa responde:

- Qual é o **valor mínimo** (em reais) e a **litragem mínima** para a ida compensar?
- Se eu pretendo abastecer um valor específico, vou **economizar ou ter prejuízo**? E quanto?

## Funcionalidades

- Menu interativo no terminal com dois tipos de cálculo.
- **Valor e litragem mínimos** para compensar o deslocamento.
- Verificação se **um valor específico de abastecimento** gera economia, com o valor economizado em reais.
- Dois cenários: o combustível que já está no tanque **é** ou **não é** do posto mais barato.
- Aceita números com **vírgula ou ponto** (`6,50` ou `6.50`).
- Avisa quando consumo ou distância são inválidos (zero ou negativos) e quando o posto "mais barato" não é realmente mais barato.
- Limpa a tela no **Windows, Linux e macOS**.

## Como funciona o cálculo

1. Calcula a diferença de preço por litro entre os dois postos.
2. Calcula o custo por quilômetro rodado em cada posto (`preço ÷ consumo`).
3. Calcula o custo do deslocamento até o posto barato, considerando ida e volta.
4. Divide o custo do deslocamento pela economia por litro para achar a **litragem mínima** e, multiplicando pelo preço do posto barato, o **valor mínimo**.
5. Compara esse mínimo com o valor que o usuário pretende abastecer.

## Como executar

Requer apenas Python 3, sem bibliotecas externas.

```bash
git clone https://github.com/miudo-rsn/calculadora-economia-combustivel.git
cd calculadora-economia-combustivel
python economia_de_combustivel.py
```

## Exemplos

**Opção 1: valor mínimo para compensar**
Consumo de 10 km/l, gasolina a R$ 6,50 no posto caro, R$ 6,00 no posto barato, a 5 km de distância:

```
=====[Se a gasolina do tanque NÃO for do posto barato]=====
Você precisa colocar no mínimo R$75.00 (12.50 litros)

=====[Se a gasolina do tanque JÁ for do posto barato]=====
Você precisa colocar no mínimo R$72.00 (12.00 litros)
```

**Opção 2: compensa abastecer um valor específico?**
Mesmos dados, tanque que não é do posto barato, pretendendo abastecer R$ 150,00:

```
Você fará economia.
Economia: R$6.25
```

## Estrutura

```
├── economia_de_combustivel.py   # código do programa
└── README.md
```

## Possíveis melhorias

- Tratar entradas que não sejam números (letras, campos vazios) sem encerrar o programa.
- Aceitar outros combustíveis, como etanol.
- Criar uma interface gráfica ou web.

## Tecnologias

- Python 3
