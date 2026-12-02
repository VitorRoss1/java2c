[English](README.md) | **Português (BR)**

# java2c

**Transpilador de um subconjunto procedural de Java para C**, escrito em C com Flex e Bison. Faz análise léxica, sintática e semântica completas, gera uma representação intermediária (código de três endereços), otimiza e emite C compilável.

Projeto em grupo da disciplina de Compiladores 1 (Engenharia de Software, UnB).

[![Docs](https://img.shields.io/badge/docs-MkDocs-blue)](https://thatsrenan.github.io/java2c/)
![C](https://img.shields.io/badge/C-Flex%20%2B%20Bison-informational)
![Testes](https://img.shields.io/badge/testes-make%20check-success)

## O que o projeto faz

Entra Java, sai C que compila e executa com o mesmo comportamento:

```java
// examples/exemplo1.java (trecho ilustrativo)
static int soma(int a, int b) {
    return a + b;
}
```

```c
/* Saída de ./protoparser --c-clean examples/exemplo1.java */
/* TODO: colar aqui a saída real gerada pelo compilador */
```

## Pipeline

```mermaid
flowchart LR
    A[Java] --> B[Lexer<br/>Flex]
    B --> C[Parser<br/>Bison]
    C --> D[AST + Tabela de símbolos]
    D --> E[Análise semântica<br/>e de fluxo]
    E --> F[IR / TAC]
    F --> G[Otimizador]
    G --> H[Código C]
```

## Destaques técnicos

- **Front-end completo:** lexer em Flex, parser em Bison, construção de AST.
- **Tabela de símbolos** como pilha de escopos com tabela hash por escopo (global, `main` implícito, método, bloco/`for`), com categoria, tipo, linha, estado de inicialização e assinatura de funções.
- **Verificações semânticas no estilo do `javac`:**
  - variável/função não declarada, redeclaração e ocultação de variáveis;
  - tipos incompatíveis em atribuições, retornos, operadores e condições;
  - `break`/`continue` fora de laço;
  - método não-`void` que não retorna em todos os caminhos;
  - código inalcançável;
  - variável lida antes de ser inicializada, considerando todos os caminhos.
- **IR em código de três endereços (TAC)** com renomeação automática de variáveis (blocos com mesmo nome, colisão com palavras reservadas de C e com temporários).
- **Otimizações sobre a IR** e **dois modos de geração de C:** com temporários (`--c`) ou com expressões em linha (`--c-clean`).
- **Constant folding** (`const_eval`) e regras de conversão como `char c = 65;`, igual ao Java.
- **Testes automatizados:** cada fase tem sua suíte (léxico, escopo, IR e codegen). No codegen, o C gerado é compilado e executado contra a saída esperada.
- **Documentação técnica** em MkDocs, com especificações de tokens, sintaxe/semântica e tabela de símbolos.

## Como rodar

Pré-requisitos: `flex`, `bison` e um compilador C.

```bash
sudo apt update && sudo apt install flex bison build-essential git -y

git clone https://github.com/thatsrenan/java2c.git
cd java2c
make
```

Uso:

```bash
./protoparser examples/exemplo1.java                          # valida o programa
./protoparser --tabela examples/escopo/E09.java               # imprime a tabela de símbolos
./protoparser --ir examples/ir/I03.java                       # imprime a IR (TAC)
./protoparser --c -o saida.c examples/codegen/C01.java        # gera C com temporários
./protoparser --c-clean -o saida.c examples/codegen/C01.java  # gera C com expressões em linha
```

O código de saída é `0` apenas quando não há erro léxico, sintático ou semântico. Erros semânticos saem no formato:

```text
ERRO SEMANTICO na linha N: <descrição>
```

## Testes

```bash
make check               # suíte completa
make test-check          # lexer contra examples/lexico/esperado.txt
make test-escopo-check   # parser + tabela de símbolos contra examples/escopo/esperado.txt
make test-ir-check       # IR (TAC) contra examples/ir/*.tac
make test-codegen-check  # C gerado, compilado e executado contra examples/codegen
```

## Estrutura do repositório

```
java2c
├── lexer/lexer.l           # análise léxica (Flex)
├── parser/parser.y         # análise sintática (Bison)
├── src/
│   ├── main.c
│   ├── symbol_table.{c,h}  # pilha de escopos + hash
│   ├── semantic_flow.{c,h} # retorno, alcançabilidade, inicialização
│   ├── const_eval.{c,h}    # expressões constantes
│   ├── ir.{c,h}            # estruturas e impressão da TAC
│   ├── ir_gen.{c,h}        # AST -> TAC
│   ├── ir_opt.{c,h}        # otimizações da IR
│   └── codegen.{c,h}       # IR -> C
├── tests/                  # scripts de conferência
├── examples/               # casos de teste por fase
├── docs/                   # documentação MkDocs
└── Makefile
```

## Documentação

Documentação completa em [`docs/`](docs/). Para rodar localmente:

```bash
pip install -r requirements-docs.txt
mkdocs serve
```

Versão publicada: <https://thatsrenan.github.io/java2c/>

## Equipe

| | Nome | GitHub |
|---|---|---|
| | Caio | [@CaioMota16](https://github.com/CaioMota16) |
| | Felype | [@Flyxs](https://github.com/Flyxs) |
| | Renan | [@thatsrenan](https://github.com/thatsrenan) |
| | Vitor Rossi | [@VitorRoss1](https://github.com/VitorRoss1) |

## Declaração de uso de IA

Por ser um tema de difícil entendimento e envolver programação complexa, a IA foi usada de forma geral durante o projeto, com diferentes modelos, como apoio à equipe. Nenhuma decisão foi tomada pela IA: todas as entregas foram revisadas pelos mantenedores e receberam correções, inclusive ajustes que ultrapassaram o escopo original. Declaração completa em [`docs/development/ai-usage.md`](docs/development/ai-usage.md).

## Como contribuir

1. Faça um fork do repositório.
2. Crie uma branch: `git checkout -b minha-feature`
3. Commit e abra um pull request.
