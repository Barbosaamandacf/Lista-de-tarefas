## Lista de Tarefas em Python

Este repositório contém uma aplicação simples para gerenciar uma lista de tarefas (to-do). Existem duas interfaces incluídas: uma versão para linha de comando e outra com interface gráfica baseada em Tkinter. O código é intencionalmente pequeno e fácil de estender.

## Funcionalidades

Versão em terminal (`lista.py`):
- Adicionar tarefas
- Listar tarefas cadastradas
- Remover tarefas pelo número exibido
- Menu interativo em loop

Versão gráfica (`lista_front.py`):
- Interface baseada em Tkinter
- Campo de entrada para novas tarefas
- Botões para adicionar e remover itens
- Exibição da lista em uma widget de lista

## Requisitos

- Python 3.8+ recomendado
- Tkinter (normalmente incluído na instalação padrão do Python)

Observação: não há dependências externas obrigatórias para executar as versões incluídas.

## Instalação (opcional)

1. Crie e ative um ambiente virtual (recomendado):

```
python -m venv .venv
source .venv/bin/activate
```

2. Se desejar, crie um arquivo `requirements.txt` com dependências adicionais e instale com:

```
pip install -r requirements.txt
```

## Como executar

Linha de comando (modo texto):

```
python lista.py
```

Interface gráfica (Tkinter):

```
python lista_front.py
```

Dicas rápidas:
- Ao executar `lista.py`, siga o menu mostrado no terminal para adicionar, listar e remover tarefas.
- Na interface gráfica, digite a tarefa no campo de entrada e clique em "Adicionar"; selecione um item e clique em "Remover" para apagá-lo.

## Estrutura do projeto

```
lista.py         # versão em linha de comando
lista_front.py   # versão com interface gráfica (Tkinter)
README.md        # instruções e documentação
```

## Notas de desenvolvimento

- O armazenamento atual é em memória (lista Python). Ao fechar o programa, as tarefas são perdidas.
- Pontos de melhoria sugeridos: salvar em arquivo JSON, adicionar busca/filtragem, adicionar testes automatizados.

## Como contribuir

- Faça um fork deste repositório, crie uma branch com sua melhoria e abra um pull request descrevendo a mudança.

