**Português** | [English](README.en.md)

# Agenda de compromissos em C

<p><img alt="C11" src="https://img.shields.io/badge/language-C11-00599C?style=flat-square&labelColor=1B2632&logo=c&logoColor=white"> <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-8A6A3F?style=flat-square&labelColor=1B2632"></a></p>

Agenda de compromissos no terminal, em C puro. Fiz para praticar lista encadeada, ponteiros e arquivos, só com a biblioteca padrão (stdio, stdlib e string).

Cada compromisso tem data, hora e uma descrição de até 80 caracteres. A lista fica sempre ordenada por data e hora: cada compromisso novo entra direto no lugar certo.

## O que dá para fazer

O menu tem 10 opções:

- inserir um compromisso;
- remover por data ou por uma palavra da descrição;
- consultar os compromissos de uma data;
- procurar por palavra;
- mudar a data de um compromisso achado por palavra;
- mudar o texto de um compromisso pela data e hora;
- salvar a agenda em `agenda.txt` e carregar de volta;
- sair, liberando toda a memória da lista.

Tecnologias: C | lista encadeada | malloc/free | arquivo texto (fprintf e fgets)

## Como rodar

```bash
gcc c-agenda-system/agenda.c -o agenda
./agenda
```

## Estrutura

```text
c-agenda-system/
`-- agenda.c    # cerca de 450 linhas
```

Feito por [Daniel Augusto Silva](https://github.com/danidds07).
