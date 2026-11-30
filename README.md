# Central PetCamp — Plataforma Integrada de Proteção e Bem-estar Animal

Aplicação de console desenvolvida em **linguagem C** no ambiente **Code::Blocks** (`CentralPetCamp.cbp`) como Prova de Conceito (PoC) do projeto de extensão **Central PetCamp: Plataforma Integrada de Proteção e Bem-Estar Animal**, do curso superior de **Tecnologia em Análise e Desenvolvimento de Sistemas (TADS)** do **IFSP Câmpus Campinas** (1º Semestre de 2026).

O projeto tem como objetivo centralizar, validar e fortalecer a conexão entre ONGs de proteção animal, protetores independentes, doadores, adotantes, padrinhos e voluntários, validando na prática a arquitetura lógica, as regras de integridade e os fluxos essenciais antes da evolução futura da plataforma para aplicação web e banco de dados relacional.

---

## Equipe e Orientação

* **Alunos:** Camila Mendes Ferreira, Camille dos Santos de Oliveira Ferreira e Matheus Henrique Fernandes da Silva
* **Curso:** Tecnologia em Análise e Desenvolvimento de Sistemas (TADS) — IFSP Câmpus Campinas
* **Período:** 1º Semestre de 2026

---

## Funcionalidades Implementadas (PoC)

A aplicação opera por meio de um menu interativo no console com cinco módulos operacionais principais:

1. **Cadastro de Responsáveis:** registro de ONGs e protetores independentes com validação de código identificador positivo e único.
2. **Cadastro de Animais:** registro de animais vinculados obrigatoriamente a um responsável válido, com controle de limite de vagas e estado inicial disponível.
3. **Consulta e Gerenciamento:** listagem e consulta de registros ativos, com regra de integridade que bloqueia a exclusão de responsáveis que possuam animais associados.
4. **Adoção e Doação via PIX:** registro de adoção com atualização imediata de disponibilidade do animal e contabilização de doações financeiras arrecadadas.
5. **Relatório Geral:** consolidação e exibição dos totais de ONGs, protetores, animais ativos e valores financeiros arrecadados.

---

## Como Funciona o Armazenamento

Os registros são persistidos localmente em dois arquivos de texto criados na pasta de execução do programa caso ainda não existam:

* `responsaveis.txt`: armazena os dados cadastrais dos responsáveis (ONGs e protetores independentes).
* `animais.txt`: armazena os registros dos animais cadastrados, seus vínculos com responsáveis e seu estado de disponibilidade.

Ao iniciar, o programa prepara as estruturas em memória, verifica os arquivos e carrega os registros existentes. Durante a execução, valida as regras de integridade e, ao encerrar pelo menu principal, salva os dados atualizados nos arquivos.

> **Importante:** Os arquivos `responsaveis.txt` e `animais.txt` devem ser mantidos na mesma pasta de execução do programa. Caso sejam removidos ou movidos, o sistema iniciará novos arquivos vazios. Na evolução futura da plataforma, essa persistência local será migrada para um banco de dados relacional em ambiente web.

---

## Instalação do Code::Blocks e do Compilador C

O **Code::Blocks** é uma IDE (Ambiente de Desenvolvimento Integrado) que permite editar códigos-fonte e gerenciar projetos em C/C++, utilizando um compilador como o **GNU GCC** para gerar o programa executável.

* **Página oficial de downloads:** [https://www.codeblocks.org/downloads/binaries/](https://www.codeblocks.org/downloads/binaries/)

### Windows
Para ambientes Windows, a forma mais simples é instalar o pacote do Code::Blocks que já inclui o compilador **MinGW / GNU GCC**:

1. Acesse a [página oficial de versões binárias](https://www.codeblocks.org/downloads/binaries/).
2. Na seção **Microsoft Windows (64 bit)**, baixe o instalador terminado em `mingw-setup.exe` (por exemplo, `codeblocks-25.03mingw-setup.exe`).
3. Execute o instalador `.exe` e avance mantendo os componentes padrão selecionados, garantindo que o **MinGW / GCC** esteja marcado.
4. Ao finalizar, abra o **Code::Blocks**.
5. Caso apareça a janela de detecção de compiladores, selecione **GNU GCC Compiler** e confirme em **OK**.

### macOS
*Atenção:* conforme informado na página oficial do projeto, as versões recentes do Code::Blocks para macOS apresentam limitações de manutenção e podem ter instabilidades dependendo da versão do sistema operacional.

Para configurar o ambiente no macOS:

1. Acesse a [página oficial de versões binárias](https://www.codeblocks.org/downloads/binaries/) e baixe o arquivo `.dmg` na seção **Mac** (ou utilize o compilador diretamente pelo Terminal).
2. Instale as ferramentas de linha de comando da Apple executando no **Terminal**:
   ```bash
   xcode-select --install
