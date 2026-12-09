# Programa em C para acompanhamento de testes de software por sprint

## Descrição

Este programa permite registrar os resultados dos testes de software realizados em cada sprint de um projeto. Com base na quantidade de testes executados e na quantidade de testes com falha, calcula a taxa de aprovação e verifica se a meta de 90% foi atingida.

O programa também apresenta as taxas registradas e um resumo com o total de testes executados, o total de falhas, a média, a maior e a menor taxa de aprovação, o desvio-padrão e a quantidade de sprints que atingiram a meta.

## Funcionalidades

- Registrar de 1 a 10 sprints.
- Informar a quantidade de testes executados e de testes com falha em cada sprint.
- Validar os valores informados pelo usuário.
- Calcular e classificar a taxa de aprovação de cada sprint.
- Exibir as taxas registradas.
- Apresentar um resumo estatístico dos resultados.
- Repetir o menu até que o usuário escolha a opção de saída.

## Requisitos

- Compilador de linguagem C, como GCC.
- Biblioteca matemática padrão (`math.h`), utilizada no cálculo do desvio-padrão.

## Como compilar

No terminal, dentro da pasta em que está o arquivo `main.c`, execute:

```bash
gcc main.c -o programa -lm
```

A opção `-lm` inclui a biblioteca matemática necessária para a função `sqrt`.

## Como executar

No Windows, execute:

```bash
programa.exe
```

No Linux ou macOS, execute:

```bash
./programa
```

## Menu do programa

- `1` — Registrar sprints.
- `2` — Exibir taxas registradas.
- `3` — Exibir resumo.
- `0` — Encerrar o programa.

## Integrantes

- Guilherme Vinicius da Silva Barboza — Matrícula: 1260211005
- Enzo Medeiros de Farias Vinagre — Matrícula: 1260215490
- Guilherme Miranda Barroso — Matrícula: 1260128073
- Lucas Almeida Monteiro — Matrícula: 1260202329
- Pedro Henrique do Carmo Caetano — Matrícula: 1260213353

## Instituição

Universidade Veiga de Almeida (UVA)  
Curso: Bacharelado em Engenharia de Software  
Disciplina: Bases de Programação  
Professor: Marcelo Perantoni  
Ano: 2026
