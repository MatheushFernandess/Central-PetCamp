# Central PetCamp - Plataforma Integrada de Proteção e Bem-estar Animal

Aplicação de console desenvolvida em **linguagem C** no ambiente **Code::Blocks** (`CentralPetCamp.cbp`) como Prova de Conceito (PoC) do projeto de extensão **Central PetCamp: Plataforma Integrada de Proteção e Bem-estar Animal**, do curso superior de **Tecnologia em Análise e Desenvolvimento de Sistemas (TADS)** do **IFSP Câmpus Campinas** (1º Semestre de 2026).

O projeto tem como objetivo centralizar, validar e fortalecer a conexão entre ONGs de proteção animal, protetores independentes, doadores, adotantes, padrinhos e voluntários, validando na prática a arquitetura lógica, as regras de integridade e os fluxos essenciais antes da evolução futura da plataforma para aplicação web e banco de dados relacional.

---

## Equipe e Orientação

* **Alunos:** Camila Mendes Ferreira, Camille dos Santos de Oliveira Ferreira e Matheus Henrique Fernandes da Silva
* **Orientador:** Carlos Eduardo Beluzo
* **Curso:** Tecnologia em Análise e Desenvolvimento de Sistemas (TADS) - IFSP Câmpus Campinas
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

* **Página oficial de downloads:** [Página oficial de versões binárias do Code::Blocks](https://www.codeblocks.org/downloads/binaries/)

### Windows
Para ambientes Windows, a forma mais simples é instalar o pacote do Code::Blocks que já inclui o compilador **MinGW / GNU GCC**:

1. Acesse a [página oficial de versões binárias do Code::Blocks](https://www.codeblocks.org/downloads/binaries/).
2. Na seção **Microsoft Windows (64 bit)**, baixe o instalador terminado em `mingw-setup.exe` (por exemplo, `codeblocks-25.03mingw-setup.exe`).
3. Execute o instalador `.exe` e avance mantendo os componentes padrão selecionados, garantindo que o **MinGW / GCC** esteja marcado.
4. Ao finalizar, abra o **Code::Blocks**.
5. Caso apareça a janela de detecção de compiladores, selecione **GNU GCC Compiler** e confirme em **OK**.

### macOS
*Atenção:* conforme informado na página oficial do projeto, as versões recentes do Code::Blocks para macOS apresentam limitações de manutenção e podem ter instabilidades dependendo da versão do sistema operacional.

Para configurar o ambiente no macOS:

1. Acesse a [página oficial de versões binárias do Code::Blocks](https://www.codeblocks.org/downloads/binaries/) e baixe o arquivo `.dmg` na seção **Mac** (ou utilize o compilador diretamente pelo Terminal).
2. Instale as ferramentas de linha de comando da Apple executando no **Terminal**:
   ```bash
   xcode-select --install
   ```
3. Conclua a instalação para habilitar o compilador **Clang / GCC**.
4. Caso utilize o Code::Blocks, verifique em **Settings > Compiler** se o compilador foi reconhecido corretamente.

### Linux
No Linux, o Code::Blocks e o compilador GCC podem ser instalados diretamente pelo gerenciador de pacotes da distribuição via **Terminal**:

* **Ubuntu, Debian e distribuições derivadas:**
  ```bash
  sudo apt update
  sudo apt install codeblocks build-essential gdb
  ```
* **Fedora:**
  ```bash
  sudo dnf install codeblocks gcc gcc-c++ gdb
  ```
* **Arch Linux e distribuições derivadas:**
  ```bash
  sudo pacman -S codeblocks gcc gdb
  ```

Após a instalação, abra o programa pelo menu de aplicativos ou digitando `codeblocks` no Terminal e selecione **GNU GCC Compiler** como compilador padrão.

---

## Como Abrir, Compilar e Executar o Projeto

### Opção 1 - Abrir o projeto diretamente pelo arquivo `.cbp`
1. Baixe ou clone este repositório no seu computador.
2. Abra o **Code::Blocks**.
3. No menu superior, clique em **File > Open...**.
4. Selecione o arquivo `CentralPetCamp.cbp` e clique em **Open**.
5. Com o projeto carregado no painel **Projects**, clique em **Build > Build and Run** (ou pressione **F9**) para compilar e executar no console.

### Opção 2 - Criar um projeto Console Application a partir do `main.c`
1. Abra o **Code::Blocks** e clique em **File > New > Project...**.
2. Selecione **Console application** e clique em **Go**.
3. Escolha a linguagem **C** (não C++) e avance.
4. Defina um nome para o projeto (por exemplo, `CentralPetCamp`), escolha a pasta desejada e selecione **GNU GCC Compiler**.
5. No painel **Projects**, abra o arquivo `main.c` gerado pelo projeto e substitua todo o seu conteúdo pelo código do arquivo `main.c` deste repositório.
6. Salve com **Ctrl + S** (ou **Command + S** no macOS) e pressione **F9** (**Build > Build and Run**).

### Opção 3 - Compilação direta via Terminal (GCC)
Caso prefira compilar e executar sem abrir a IDE:

```bash
gcc main.c -o CentralPetCamp
./CentralPetCamp
```
*(No Windows, execute `CentralPetCamp.exe` no Prompt de Comando ou PowerShell.)*

### Teste rápido do compilador
Para confirmar se o compilador C está funcionando corretamente no seu ambiente, você pode testar um programa mínimo:

```c
#include <stdio.h>

int main(void) {
    printf("Compilador C configurado com sucesso!\n");
    return 0;
}
```

---

## Estrutura do Projeto e Arquitetura do Código

### Arquivos do Repositório
```text
Central-PetCamp/
├── main.c                 # Código-fonte principal da Prova de Conceito em C
├── CentralPetCamp.cbp     # Arquivo de projeto do Code::Blocks
├── responsaveis.txt       # Base local de responsáveis (gerada na execução)
├── animais.txt            # Base local de animais (gerada na execução)
└── README.md              # Documentação, instalação e guia de uso
```

### Estrutura Lógica do Programa (`main.c`)
* **Estruturas de Dados (`struct`):**
  * Registro de **Responsável**: armazena código identificador único, nome da instituição ou protetor, tipo de atuação e vínculo com animais cadastrados.
  * Registro de **Animal**: armazena código identificador único, nome, características, código do responsável vinculado e indicador de status (disponível ou adotado).
* **Vetores e Contadores em Memória:** gerenciam a capacidade máxima de cadastros ativos, os totais de registros e os acumuladores de valores arrecadados via doação.
* **Rotinas e Funções Principais:**
  * Inicialização de estruturas e carregamento dos dados de `responsaveis.txt` e `animais.txt`.
  * Menu principal interativo em laço de repetição com limpeza de buffer e validação de entradas.
  * Cadastro de responsáveis e de animais com verificação de códigos positivos, unicidade de identificadores e existência de responsável válido.
  * Consulta, gerenciamento e exclusão protegida por regra de integridade referencial (impedindo excluir responsável com animal vinculado).
  * Registro de adoção e doação via PIX com atualização de status e somatório financeiro.
  * Emissão de relatório geral consolidado e gravação final dos dados antes do encerramento.

---

## Referências Oficiais

* **Code::Blocks IDE - Documentação e Downloads Oficiais:** [Site oficial do Code::Blocks](https://www.codeblocks.org/)
* **GNU Compiler Collection (GCC) - Documentação Oficial:** [Documentação do GCC](https://gcc.gnu.org/onlinedocs/)
* **MinGW-w64 - Ambiente GCC para Windows:** [Site oficial do MinGW-w64](https://www.mingw-w64.org/)
* **ISO/IEC 9899 - Especificação Oficial da Linguagem de Programação C:** [Página oficial da norma ISO/IEC 9899](https://www.iso.org/standard/74528.html)
* **Brasil - Lei Geral de Proteção de Dados Pessoais (LGPD - Lei nº 13.709/2018):** [Texto oficial da Lei nº 13.709/2018 no Planalto](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)
* **Instituto Federal de Educação, Ciência e Tecnologia de São Paulo (IFSP Câmpus Campinas):** [Portal do IFSP Câmpus Campinas](https://cmp.ifsp.edu.br/)
