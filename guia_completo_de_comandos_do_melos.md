# Guia Completo e Tutorial de Comandos do Melos

O **Melos** é uma ferramenta de linha de comando (CLI) desenvolvida para gerenciar projetos Dart e Flutter com múltiplos pacotes (monorepos). Ele facilita o vínculo de dependências locais, execução de scripts, versionamento automatizado e publicação de pacotes.

---

## 🌐 Opções Globais

Antes de explorar os comandos específicos, conheça as flags que podem ser utilizadas com qualquer comando do Melos:

* `-h, --help`: Exibe as informações de ajuda e uso do Melos ou de um comando específico.
* `--verbose`: Habilita logs detalhados (útil para depurar erros de execução).
* `--sdk-path`: Define o caminho do SDK do Dart/Flutter a ser utilizado. Tem precedência sobre o `melos.yaml` e a variável de ambiente `MELOS_SDK_PATH`. Use `"auto"` para usar o SDK global do sistema.

---

## 🎯 Filtros de Pacotes (Package Filtering)

Vários comandos do Melos suportam filtros para que você execute ações apenas em pacotes específicos do seu monorepo. Os principais são:

| Flag | Descrição |
| :--- | :--- |
| `--scope=<glob>` | Inclui apenas pacotes cujos nomes correspondam ao padrão (ex: `--scope="app_*"`). |
| `--ignore=<glob>` | Exclui pacotes cujos nomes correspondam ao padrão. |
| `--[no-]flutter` | Filtra apenas pacotes que dependem (ou não, com `--no-flutter`) do Flutter SDK. |
| `--[no-]private` | Inclui ou exclui pacotes marcados com `publish_to: "none"`. |
| `--[no-]published` | Filtra pacotes cuja versão atual já existe (ou não) no `pub.dev`. |
| `--dir-exists=<dir>` | Inclui apenas pacotes que contenham uma pasta específica (ex: `--dir-exists="test"`). |
| `--file-exists=<file>` | Inclui apenas pacotes que contenham um arquivo específico. |
| `--depends-on=<pkg>` | Inclui apenas pacotes que dependem de um pacote específico. |
| `--no-depends-on=<pkg>` | Inclui apenas pacotes que **não** dependem de um pacote específico. |
| `--diff=<ref>` | Filtra pacotes que sofreram alterações em relação a um commit/branch (ex: `--diff=main`). |
| `--include-dependents` | Inclui todos os pacotes que dependem dos pacotes filtrados. |
| `--include-dependencies` | Inclui todas as dependências dos pacotes filtrados. |

---

## 🛠️ Comandos Disponíveis e Tutoriais

### 1. `melos init`
**O que faz:** Inicializa um novo workspace do Melos na pasta atual, criando a estrutura básica e o arquivo de configuração `melos.yaml`.

#### 📖 Tutorial de Uso:
1. Crie uma pasta para o seu monorepo e acesse-a:
   ```bash
   mkdir meu_monorepo && cd meu_monorepo
   ```
2. Execute o comando de inicialização:
   ```bash
   melos init
   ```
3. Siga as instruções interativas no terminal (nome do workspace e caminho dos pacotes, geralmente `packages/**` ou `apps/**`).

---

### 2. `melos bootstrap` (ou `melos bs`)
**O que faz:** Inicializa o workspace, vincula os pacotes locais entre si (via `pubspec_overrides.yaml`) e instala todas as dependências externas (`dart pub get` / `flutter pub get`). Suporta filtros de pacotes.

#### 📖 Tutorial de Uso:
Sempre que clonar o repositório, adicionar um novo pacote ou alterar dependências no `pubspec.yaml`:
```bash
# Vincula e baixa dependências de todos os pacotes
melos bootstrap

# Ou usando o atalho:
melos bs

# Aplicando apenas aos pacotes Flutter:
melos bs --flutter
```

---

### 3. `melos clean`
**O que faz:** Limpa o workspace e todos os pacotes, removendo arquivos temporários do Pub e das IDEs (como `.packages`, `.flutter-plugins`, `pubspec_overrides.yaml`, etc.). Suporta filtros de pacotes.

#### 📖 Tutorial de Uso:
Quando enfrentar conflitos de cache ou problemas de resolução de dependências:
```bash
# Limpa todo o workspace
melos clean

# Limpa e logo em seguida reinstala tudo do zero
melos clean && melos bootstrap
```

---

### 4. `melos list`
**O que faz:** Lista os pacotes locais encontrados no workspace em diversos formatos. Suporta filtros de pacotes.

#### 📖 Tutorial de Uso:
```bash
# Lista simples com os nomes dos pacotes
melos list

# Lista detalhada (mostra versão, caminho e se é privado)
melos list -l

# Exibe o grafo de dependências entre os pacotes em formato JSON ou Graphviz
melos list --graph
melos list --gviz

# Lista apenas pacotes que possuem pasta de testes
melos list --dir-exists="test"
```

---

### 5. `melos exec`
**O que faz:** Executa um comando arbitrário do terminal dentro do diretório de cada pacote filtrado.

#### Opções exclusivas do `exec`:
* `-c, --concurrency`: Define quantos pacotes rodam simultaneamente (padrão: `8`).
* `-f, --[no-]fail-fast`: Interrompe a execução imediatamente se o comando falhar em algum pacote.
* `-o, --[no-]order-dependents`: Executa primeiro nos pacotes base (folhas) e depois nos que dependem deles (ideal para geração de código como `build_runner`).

#### 📖 Tutorial de Uso:
```bash
# Roda "dart test" em todos os pacotes que possuem a pasta "test"
melos exec --dir-exists="test" -- dart test

# Roda o build_runner respeitando a ordem de dependência e parando se houver erro
melos exec -o -f --depends-on="build_runner" -- dart run build_runner build --delete-conflicting-outputs

# Atualiza dependências apenas nos pacotes modificados em relação à branch main
melos exec --diff=main -- dart pub upgrade
```
*(Nota: Sempre utilize `--` antes do comando que será executado dentro dos pacotes).*

---

### 6. `melos run`
**O que faz:** Executa scripts personalizados definidos dentro da seção `scripts:` do seu arquivo `melos.yaml`.

#### 📖 Tutorial de Uso:
1. Configure seus scripts no `melos.yaml`:
   ```yaml
   name: meu_projeto
   packages:
     - packages/**

   scripts:
     analyze:
       run: melos exec -- dart analyze .
       description: Executa o analisador estático em todos os pacotes.
     test:
       run: melos exec --dir-exists="test" -- flutter test
       description: Executa os testes em todos os pacotes que possuem pasta test.
   ```
2. Execute o menu interativo no terminal:
   ```bash
   melos run
   ```
   *(Você verá a lista numerada para escolher o script).*
3. Ou execute diretamente pelo nome (ideal para CI/CD):
   ```bash
   melos run analyze
   ```

---

### 7. `melos analyze`
**O que faz:** Analisa todos os pacotes do projeto em busca de problemas de código e lints em uma única execução. Permite configurar níveis de severidade e suporta filtros.

#### 📖 Tutorial de Uso:
```bash
# Analisa todos os pacotes do workspace
melos analyze

# Falha o comando caso existam avisos (warnings) ou infos além de erros
melos analyze --fatal-warnings
melos analyze --fatal-infos

# Analisa apenas um pacote específico
melos analyze --scope="shared_models"
```

---

### 8. `melos format`
**O que faz:** Formata o código-fonte Dart de maneira idiomática em todo o workspace usando o `dart format`.

#### 📖 Tutorial de Uso:
```bash
# Formata todos os arquivos .dart do projeto
melos format

# Verifica se há arquivos fora do padrão sem alterá-los (excelente para pipelines de CI)
melos format --set-exit-if-changed
```

---

### 9. `melos version`
**O que faz:** Versiona pacotes automaticamente e gera arquivos `CHANGELOG.md` com base no histórico de commits seguindo a especificação **Conventional Commits** (`feat:`, `fix:`, `chore:`, etc.).

#### 📖 Tutorial de Uso:
1. Certifique-se de que suas alterações estão commitadas seguindo o padrão (ex: `feat(api): adiciona endpoint de login`).
2. Execute o comando de versionamento:
   ```bash
   melos version
   ```
3. O Melos irá:
   * Detectar quais pacotes foram alterados.
   * Calcular a nova versão (Major, Minor ou Patch) baseada nos commits.
   * Atualizar o `pubspec.yaml` e o `CHANGELOG.md` de cada pacote.
   * Criar uma tag Git para o release.

---

### 10. `melos publish`
**O que faz:** Publica no `pub.dev` quaisquer pacotes (ou versões) que ainda não foram publicados. Por segurança, o modo **dry-run** (simulação) vem ativado por padrão.

#### 📖 Tutorial de Uso:
```bash
# 1. Simula a publicação para verificar se há erros ou avisos nos pacotes
melos publish

# 2. Efetiva a publicação real no pub.dev (requer confirmação)
melos publish --no-dry-run

# Publica sem pedir confirmação interativa (uso em CI/CD)
melos publish --no-dry-run --yes
```