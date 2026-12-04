# Taller — Java e Pascal

Repositório de exercícios e trabalhos de um taller (oficina/curso) de programação, com módulos em Java e em Pascal. O material está organizado por aula (`clase`) e inclui provas (`parciales`).

> TODO — confirmar: o nome da instituição/curso e o ano do taller não aparecem no repositório. Se quiser, complete essa informação aqui.

## Estrutura

```
taller/
├── modulo java/
│   ├── TP_ProyectoAlumnos/      # Projeto NetBeans (Ant) — src/tema1 a src/tema4
│   ├── modulo-java-clase1/      # Projeto Maven — Java 21
│   ├── parciales/
│   └── PaqueteLectura.jar
└── modulo pascal/
    ├── clase 0/ … clase 5/      # Exercícios por aula
    ├── parciales/
    └── supermercado.pas         # Programa-exemplo: vendas de supermercado
```

## Módulo Java

- **`modulo-java-clase1`** — projeto Maven (`pom.xml`), Java 21, classe principal `com.mycompany.modulo.java.clase1.ModuloJavaClase1`.
- **`TP_ProyectoAlumnos`** — projeto NetBeans/Ant (`build.xml`), com o código-fonte em `src/tema1`, `src/tema2`, `src/tema3` e `src/tema4`.
- **`PaqueteLectura.jar`** — biblioteca incluída no módulo (não foi verificado o conteúdo do `.jar`).

## Módulo Pascal

- Exercícios organizados por aula: `clase 0` a `clase 5`, além da pasta `parciales`.
- **`supermercado.pas`** — programa que simula vendas de um supermercado usando uma **árvore binária** (clientes por DNI, cada um com uma **lista ligada** de compras) e um vetor com a contagem de vendas por sucursal. Ao final, ele informa quantas compras acima de um valor um DNI fez e qual sucursal teve mais vendas. Os dados de venda são gerados aleatoriamente no próprio programa (`random`).

## Como rodar

### Pascal

```bash
fpc "modulo pascal/supermercado.pas"
./supermercado
```

### Java — modulo-java-clase1 (Maven)

```bash
cd "modulo java/modulo-java-clase1"
mvn compile exec:java
```

### Java — TP_ProyectoAlumnos

Abra a pasta `modulo java/TP_ProyectoAlumnos` no NetBeans (projeto Ant) e execute o projeto.

> TODO — confirmar: os comandos acima são os usuais para cada tipo de projeto; o repositório não traz instruções de execução.

## Observações

- O repositório contém arquivos compilados junto ao código-fonte (por exemplo, o binário `supermercado`, `supermercado.o` e o `PaqueteLectura.jar`). Vale avaliar se eles devem continuar versionados ou entrar no `.gitignore`.
- Os nomes de pastas e comentários do código estão em espanhol, seguindo o material original do curso.
