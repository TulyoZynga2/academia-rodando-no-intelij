# 🎤 Guia de Defesa — Sistema de Academia

> Use isto como cola. Tudo aqui aponta para **arquivo + número da linha** reais
> do projeto. Treine falar o caminho do cadastro em voz alta pelo menos 2x.

---

## ⚡ As 3 perguntas que ele SEMPRE faz (decore estas)

### 1) "Explique uma opção do menu (cadastro) linha por linha — começa na View e termina no Controller?"
**Resposta:** sim. O fluxo é **View → Controller → Repository**. Veja a seção
"Cadastro passo a passo" abaixo.

### 2) "Onde os cadastros estão armazenados em memória? Mostre a declaração da variável E a linha que coloca a informação nela."
- **Declaração da variável:** `Repositorio.java`, **linha 34** → `protected List<T> registros;`
- **Inicialização:** `Repositorio.java`, **linha 39** → `this.registros = new ArrayList<>();`
- **Onde a informação entra na variável:** `Repositorio.java`, **linha 50** → `registros.add(entidade);`

> Frase pronta: *"Os cadastros ficam em memória numa coleção `List` chamada
> `registros`, declarada na linha 34 do `Repositorio`. Quando salvo um aluno,
> a linha 50 (`registros.add(entidade)`) coloca o objeto dentro dessa lista."*

### 3) "Onde está o path do arquivo .txt e onde o código grava nele?"
- **Path do txt:** `LogService.java`, **linhas 20–21**
  → `PASTA = "logs"` e `ARQUIVO = PASTA + "/sistema.log"`
- **Onde grava no txt:** `LogService.java`, **linhas 43–44**
  → `new PrintWriter(new FileWriter(ARQUIVO, true))` e `writer.println(...)`

> ⚠️ **Distinção importante (fale isso!):** neste projeto a **persistência dos
> dados** é por **serialização** em arquivos `.dat` (pasta `dados/`), e o
> requisito de **arquivo .txt** é atendido pelo **log de atividades**
> (`logs/sistema.log`). São duas coisas separadas que o enunciado pede.
> - Path do arquivo de **dados** (serialização): `Repositorio.java`, **linha 38** → `caminhoArquivo = PASTA_DADOS + File.separator + nomeArquivo`
> - Onde **grava os dados**: `Repositorio.java`, **linha 131** → `saida.writeObject(registros);`

---

## 🧭 Cadastro passo a passo (decore este caminho)

Exemplo: opção **"Cadastrar aluno"** do menu.

**1. VIEW — `AlunoView.java`**
- Linha 33: lê a opção do menu com `InputUtil.lerInteiro("Opcao")`.
- Linha 37: o `switch` chama `case 1 -> cadastrar();`.
- Linhas 59–73: o método `cadastrar()` lê do teclado nome, CPF, telefone,
  endereço, matrícula, id do plano e data (cada um via `InputUtil`).
- Linha 69: monta o objeto `Endereco` (composição).
- **Linhas 75–76:** chama o Controller →
  `controller.cadastrar(nome, cpf, telefone, endereco, matricula, planoId, data)`.
  👉 *A View não tem regra de negócio — ela só coleta dados e repassa.*

**2. CONTROLLER — `AlunoController.java`** (método `cadastrar`, linhas 26–40)
- Linhas 28–33: **validações** (nome obrigatório; CPF não pode repetir) →
  lançam `DadosInvalidosException` se algo estiver errado.
- Linha 35: **valida a chave estrangeira** → `planoController.buscarPorId(planoId)`
  (o plano precisa existir).
- Linhas 37–38: cria o objeto `Aluno` (model).
- **Linha 39:** manda persistir → `return repository.salvar(aluno);`

**3. REPOSITORY — `Repositorio.java`** (método `salvar`, linhas 48–55)
- Linha 49: gera o id automático → `entidade.setId(proximoId++)`.
- **Linha 50: guarda em memória** → `registros.add(entidade)`.
- Linha 51: **persiste em arquivo** → `persistir()` (serialização, linha 131).
- Linhas 52–53: **grava no log .txt** → `LogService.registrar("CADASTRO", ...)`.

> Resumo em uma frase: *"A View coleta e repassa, o Controller valida e cria o
> objeto, o Repository guarda na lista, serializa em arquivo e registra no log."*

---

## 📋 "Mostre no código onde está cada requisito"

| Requisito | Arquivo | Linha / detalhe |
|---|---|---|
| **Coleções em memória** | `Repositorio.java` | linha 34 (`List<T> registros`); `Treino.java` usa `List<Integer>` |
| **Persistência em arquivos** | `Repositorio.java` | linha 131 (`writeObject`), linha 38 (path `.dat`) |
| **CRUD - Cadastro** | `Repositorio.java` | linha 48 `salvar()` |
| **CRUD - Listagem** | `Repositorio.java` | linha 87 `listarTodos()` |
| **CRUD - Alteração** | `Repositorio.java` | linha 58 `atualizar()` |
| **CRUD - Deleção** | `Repositorio.java` | linha 67 `deletar()` |
| **Relacionamento entre CRUDs (FK)** | `AlunoController.java` linha 35; `TreinoController.java` linhas 37–39; `PagamentoController.java` (valida `alunoId`) | ids como chave estrangeira |
| **Herança + superclasse comum** | `Pessoa.java` | superclasse de `Aluno` e `Instrutor` |
| **Classe abstrata** | `Pessoa.java`, `Plano.java`, `Exercicio.java` | declaradas `abstract` |
| **Método abstrato nas filhas** | `Pessoa.getTipo()` | implementado em `Aluno` (linha 42) e `Instrutor` |
| **Polimorfismo de sobrescrita** | `PlanoMensal`/`PlanoTrimestral` `calcularValorFinal()`; `Musculacao`/`Cardio` `calcularCaloriasEstimadas()` | mesma assinatura, comportamento diferente |
| **Polimorfismo de sobrecarga** | `Aluno.java` | `calcularMensalidade()`, `(int meses)`, `(int meses, double desconto)` |
| **Interface útil** | `Pagavel.java` (implementada por `Aluno`); `Identificavel.java` | contrato de cobrança / id |
| **Encapsulamento** | qualquer model | atributos `private` + getters/setters; construtor `protected` em `Pessoa` |
| **Tratamento de exceções** | `AlunoView.java` linhas 35/45 (try/catch); exceções em `util/exceptions/` | |
| **MVC** | pastas `model/`, `view/`, `controller/` | separação física |
| **Laço (do/while, for, foreach)** | `AlunoView.java` linha 25 (`do/while`); linha 86 (`for`); `Repositorio` (foreach) | |
| **Controle (if, switch)** | `AlunoView.java` linha 36 (`switch`); controllers (`if/else`) | |
| **Log em .txt** | `LogService.java` | path linhas 20–21; grava linhas 43–44 |
| **Código limpo/modular** | generics no `Repositorio`, nomes descritivos, métodos curtos | |

---

## ❓ Perguntas-armadilha + respostas prontas

**"Por que usaram `.dat` (serialização) e não txt para os dados?"**
> O enunciado pede *persistência em arquivo* **e** *serialização* como itens
> separados. Resolvemos os dois com `ObjectOutputStream`, que grava os objetos
> direto em arquivo. O requisito de **.txt** é atendido pelo **log de atividades**.

**"Onde está a serialização exatamente?"**
> `Repositorio.java`: grava na **linha 131** (`writeObject`) e lê na **linha 120**
> (`readObject`). As entidades implementam `Serializable` (ex.: `Pessoa` linha 17).

**"Como funciona a chave estrangeira sem banco de dados?"**
> Guardamos só o **id** da entidade relacionada (ex.: `Aluno` guarda `planoId`,
> `Pagamento` guarda `alunoId`). Antes de salvar, o Controller confere se esse
> id existe (`AlunoController` linha 35). Na hora de exibir, resolvemos o id
> para o nome (ex.: `TreinoView` busca o aluno pelo id).

**"Cadê o polimorfismo na prática, rodando?"**
> No menu de Exercícios, opção Listar: o mesmo laço chama
> `calcularCaloriasEstimadas(30)` e cada objeto responde diferente —
> Musculação dá ~225 kcal e Cardio ~528 kcal, sem `if` checando o tipo.

**"Por que o `Repositorio` é genérico (`<T>`)?"**
> Para escrever o CRUD e a serialização **uma vez só** e reaproveitar em todos
> os 6 repositórios (Aluno, Plano, etc.). Cada repo só informa o nome do
> arquivo. É o princípio DRY / Clean Code.

**"O que acontece se eu digitar uma letra onde era número?"**
> O `InputUtil` captura o `NumberFormatException` e lança um
> `DadosInvalidosException` com mensagem amigável; a View tem `try/catch`
> (linha 45) que mostra o erro sem quebrar o programa.

**"Onde a aplicação começa?"**
> `Main.java`: instancia os Controllers e Views (injeção de dependência manual),
> conecta tudo e chama `menu.iniciar()`.

---

## 🗣️ Dicas finais de apresentação

- Abra o projeto **já com os arquivos-chave em abas**: `AlunoView`,
  `AlunoController`, `Repositorio`, `LogService`. São os que ele mais pede.
- Quando ele pedir um requisito, **diga o arquivo, role até a linha e leia**.
  Não tente decorar tudo — saiba *onde* está.
- Se travar, volte sempre ao mantra: **View coleta → Controller valida e cria
  → Repository guarda, serializa e loga.**
- Cada integrante deve conseguir explicar **o sistema todo**, não só o módulo
  dele (a defesa é individual).
