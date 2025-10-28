# creche-app

Aplicação Java 17 + Maven + Swing para gerenciamento de creche.

## Rodando no VS Code
1. Instale o **Java 17** (ou superior) e a extensão **Extension Pack for Java**.
2. Abra o VS Code e faça `File > Open Folder...` apontando para esta pasta **creche-app**.
3. Aguarde o Maven baixar as dependências.
4. Para executar:
   - Pelo terminal: `mvn -q exec:java`
   - Ou `Run > Run Without Debugging` no `Main.java`.

## Configuração do Banco (MySQL)
Edite `src/main/java/br/undb/creche/db/Conexao.java`:
- `DB_URL` exemplo: `jdbc:mysql://localhost:3306/creche?useSSL=false&serverTimezone=UTC`
- `DB_USER` exemplo: `appcreche`
- `DB_PASS` a senha que você definiu

## Estrutura
A estrutura segue as camadas **model**, **dao**, **service** e **view** com `MainFrame` e painéis por funcionalidade.
