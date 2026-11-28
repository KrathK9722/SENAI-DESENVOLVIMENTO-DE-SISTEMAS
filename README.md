# SENAI · Técnico em Desenvolvimento de Sistemas

Atividades e projetos que desenvolvi no curso Técnico em Desenvolvimento de Sistemas do SENAI (Brusque/SC), em C, C#, Python e Portugol, desde a lógica de programação até sistemas com menus, validação de dados e estruturas encadeadas.

Este repositório junta os antigos `SENAI-SYSTEMDEV-C`, `SENAI-SYSTEMDEV-PORTUGOL`, `SENAI-SYSTEMDEV-PYTHON` e `CSHARP-SENAI`, mantendo o histórico de commits de todos eles.

## Destaques

### Sistema de Gerenciamento de Tarefas e Usuários (C) · individual

[`C/Test Work #2/work2_arthur-kochan.c`](C/Test%20Work%20%232/work2_arthur-kochan.c) · cerca de 1.000 linhas

Sistema em console com dois cadastros ligados por ponteiros:

- **Duas listas encadeadas com alocação dinâmica** (`malloc`/`free`): uma de usuários (`Pessoa`) e outra de tarefas (`Tarefa`). Cada tarefa aponta para o usuário responsável.
- **CRUD completo:** criar, listar, buscar, alterar status e remover, religando os nós da lista na remoção. Ao remover um usuário, as tarefas dele ficam sem responsável, sem deixar ponteiros soltos.
- **Regras de negócio:** o nível do usuário (júnior, pleno ou sênior) limita a dificuldade das tarefas que ele pode assumir, o e-mail é validado e os IDs são sequenciais e únicos.
- Filtros por tarefas pendentes, concluídas e de maior prioridade.

### Sistema de Estoque (C)

[`C/Test Work #1/work.c`](C/Test%20Work%20%231/work.c) · cerca de 600 linhas

Cadastro, listagem e busca de produtos, produto mais caro e valor total em estoque, com validação de nome vazio, preço e estoque negativos, limite de produtos e opções inválidas.

### Simulador de LMS (Python e Portugol)

- [`Python/`](Python/): sistema de gestão escolar com contas e menus diferentes para professor, aluno, coordenador e desenvolvedor.
- [`Portugol/Project/`](Portugol/Project/): simulação de registro e análise de notas, com todos os desafios extras da atividade.

## Estrutura

| Pasta | Conteúdo |
| --- | --- |
| [`C/`](C/) | Cerca de 40 exercícios (condicionais, vetores, matrizes, funções) e os trabalhos avaliativos Test Work 1 e 2 |
| [`CSharp/`](CSharp/) | Exercícios de console em C# com validação de entrada |
| [`Python/`](Python/) | Enunciado e solução do simulador de LMS |
| [`Portugol/`](Portugol/) | 25 exercícios com enunciados e o projeto de notas |

## Como rodar

Os programas em C já têm um `.exe` para Windows ao lado do código, para rodar direto. Para compilar:

```sh
gcc "C/Test Work #2/work2_arthur-kochan.c" -o tarefas
```

Alguns programas usam `windows.h` e são feitos para o terminal do Windows. O C# abre pela solução `CSharp/CSHARP-SENAI.slnx` no Visual Studio, e o Portugol roda no [Portugol Webstudio](https://portugol.dev/).

---

Arthur Henrique Kochan · [GitHub](https://github.com/KrathK9722)
