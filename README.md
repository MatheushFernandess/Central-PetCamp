# Central PetCamp — Prova de Conceito (PoC) em C

Aplicação de console desenvolvida em **linguagem C** no ambiente **Code::Blocks** (`CentralPetCamp.cbp`) como Prova de Conceito (PoC) do projeto de extensão **Central PetCamp: Plataforma Integrada de Proteção e Bem-Estar Animal**, do curso superior de **Tecnologia em Análise e Desenvolvimento de Sistemas (TADS)** do **IFSP Câmpus Campinas** (1º Semestre de 2026).

O projeto tem como objetivo centralizar e fortalecer a conexão entre ONGs de proteção animal, protetores independentes, doadores, adotantes e voluntários, validando na prática a arquitetura lógica, as regras de integridade e os fluxos essenciais antes da evolução futura da plataforma para aplicação web e banco de dados relacional.

---

## Equipe e Orientação

* **Alunos:** Camila Mendes Ferreira, Camille dos Santos de Oliveira Ferreira e Matheus Henrique Fernandes da Silva
* **Curso:** Tecnologia em Análise e Desenvolvimento de Sistemas (TADS) — IFSP Câmpus Campinas
* **Período:** 1º Semestre de 2026

---

## Funcionalidades Implementadas (PoC)

A aplicação opera por meio de um menu interativo no console com cinco módulos principais:

1. **Cadastro de Responsáveis:** registro de ONGs e protetores independentes com validação de código identificador positivo e único.
2. **Cadastro de Animais:** registro de animais vinculados obrigatoriamente a um responsável válido, com controle de limite de vagas e estado inicial disponível.
3. **Consulta e Gerenciamento:** listagem e consulta de registros ativos, com regra de integridade que bloqueia a exclusão de responsáveis que possuam animais associados.
4. **Adoção e Doação via PIX:** registro de adoção com atualização imediata de disponibilidade do animal e contabilização de doações financeiras arrecadadas.
5. **Relatório Geral:** consolidação e exibição dos totais de ONGs, protetores, animais ativos e valores financeiros arrecadados.

---

## Estrutura de Arquivos do Repositório

```text
Central-PetCamp/
├── main.c                 # Código-fonte principal da Prova de Conceito em C
├── CentralPetCamp.cbp     # Arquivo de projeto do Code::Blocks (opcional)
├── responsaveis.txt       # Arquivo local gerado automaticamente para responsáveis
├── animais.txt            # Arquivo local gerado automaticamente para animais
└── README.md              # Documentação e guia de compilação e execução
```

> **Nota sobre persistência:** Nesta etapa acadêmica inicial (PoC), os registros são armazenados localmente em `responsaveis.txt` e `animais.txt` para permitir testes contínuos entre execuções. Na evolução futura do produto, esse armazenamento será migrado para um banco de dados relacional em ambiente web.

---

## Como Compilar e Executar no Code::Blocks

### Pré-requisitos
* **Code::Blocks** instalado com o compilador **GNU GCC Compiler** (no Windows, recomenda-se a versão com MinGW incluído, disponível em [codeblocks.org](https://www.codeblocks.org/downloads/binaries/)).

### Passo a passo
1. Baixe ou clone este repositório no seu computador.
2. Abra o **Code::Blocks**.
3. Caso o repositório contenha o arquivo `CentralPetCamp.cbp`, clique em **File > Open...** e selecione-o.
   * *Alternativa a partir de `main.c`:* crie um novo projeto em **File > New > Project... > Console application > C**, substitua o conteúdo do `main.c` gerado pelo `main.c` deste repositório e salve (`Ctrl + S`).
4. Clique em **Build > Build and Run** (ou pressione **F9**) para compilar e executar o programa no terminal.
5. Ao encerrar pelo menu principal, os arquivos `responsaveis.txt` e `animais.txt` serão atualizados na pasta de execução do projeto.

### Compilação via Terminal (Opcional)
Caso prefira compilar diretamente via linha de comando com o GCC:

```bash
gcc main.c -o CentralPetCamp
./CentralPetCamp
```
*(No Windows, execute `CentralPetCamp.exe`.)*
