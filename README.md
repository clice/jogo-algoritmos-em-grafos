# A Ilha do Tesouro Perdido — Algoritmos em Grafos

Projeto de implementação da disciplina de Algoritmos em Grafos, desenvolvido durante a graduação em Ciência da Computação.

## Equipe

- Clice Bezerra Brito Romão
- José Lucas Ângelo dos Santos
- Nájla Maria Cavalcante dos Reis

## Objetivo

Aplicar algoritmos em grafos por meio de um jogo em Python. O jogador explora uma ilha com regiões, criaturas, itens e perigos, procurando recuperar o tesouro e retornar à praia antes de esgotar seus movimentos. O mapa é visualizado durante a execução.

## Tecnologias

- Python 3.
- NetworkX: criação e manipulação de grafos.
- Matplotlib: visualização.
- Colorama: formatação da saída no terminal.

## Organização

- `main.py`: ponto de entrada do jogo.
- `helpers/`: funções auxiliares de geração, opções e sorteios.
- `objetos/`: classes que representam os elementos do jogo.
- `arquivos/`: enunciado original do projeto.

## Execução

Com Python 3 e pip instalados, a partir da raiz do repositório:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install networkx matplotlib colorama
python main.py
```

Os comandos acima são destinados ao Linux/WSL. No PyCharm Community, é possível criar um ambiente virtual em `File > Settings > Project > Python Interpreter` e instalar as mesmas bibliotecas. No VS Code, selecione o interpretador do ambiente virtual com a extensão Python.

O jogo utiliza visualização gráfica; o ambiente precisa suportar a abertura das janelas do Matplotlib. As versões originais das dependências não estão fixadas nesta documentação e a execução não foi revalidada em ambiente atual.

## Vídeo explicativo

[Projeto de Algoritmos em Grafos: Jogo A Ilha do Tesouro Perdido (The Game)](https://drive.google.com/file/d/1cyOt5iZdzsswfrmOyjR43DGxIQVatVcG/view?usp=sharing)

## Status

Trabalho acadêmico arquivado, mantido para preservação do histórico de formação.
