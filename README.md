**Português** | [English](README.en.md)

# Sistema de Agenda em C

<p><img alt="C11" src="https://img.shields.io/badge/language-C11-00599C?style=flat-square&labelColor=1B2632&logo=c&logoColor=white"> <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-8A6A3F?style=flat-square&labelColor=1B2632"></a></p>

**Agenda de contatos no terminal, em C puro**: adiciona, lista, edita, remove e busca contatos, salvos em arquivo.

Aplicação de terminal para cadastrar, listar, editar, remover e buscar contatos, com persistência em arquivo. Fiz esse projeto pra praticar structs, manipulação de arquivos e organização de código em C, sem bibliotecas externas — só stdio, stdlib e string da biblioteca padrão.

## Funcionalidades

- Adicionar contato
- Listar contatos cadastrados
- Editar contato existente
- Remover contato
- Buscar contato
- Armazenamento persistente em arquivo (leitura e escrita via fopen/fread/fwrite)

## Tecnologias

- C
- Biblioteca padrão (stdio, stdlib, string)
- Structs para modelar os contatos
- Manipulação de arquivos para persistência dos dados

## Como executar

```
gcc agenda.c -o agenda
./agenda
```

## Estrutura do projeto

```
c-agenda-system/
├── agenda.c
└── README.md
```

## Autor

Daniel Augusto Silva
