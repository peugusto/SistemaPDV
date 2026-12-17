# SistemaPDV

A point of sale system for Windows, built in Java for **Casa Rural**, a neighborhood grocery store. It was made to replace paper, bringing sales, cash register, stock and customer tabs into one place. It is currently being tested with the store.

The people at the counter have no technical background. So it works without internet, runs almost entirely from the keyboard, and says what to do when something goes wrong.

![Sale screen with five products on the receipt](docs/prints/venda.png)

> The interface is in Portuguese, the language of the store. Screenshots use a demo database: customers, sales and amounts are fictitious.

**Want the full story?** [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) explains the problem, the architecture, the flow of each operation and the result, in the STAR format.

## What it does

**Sales**
- Barcode scanner, short codes, search by name and products weighed on a scale.
- Payment in cash, card, PIX (Brazilian instant payment) or store credit, including split payments.
- Suspend a cart and resume it later. Discounts require a PIN.
- Cancel, return and exchange past sales.

**Store credit (*fiado*)**
- Credit limit per customer and automatic blocking when a purchase stays unpaid for more than 30 days.
- Partial payments that settle the oldest purchases first, with reversal.
- Products that cannot be sold on credit.

**Cash register and stock**
- Open, withdraw, add cash and close, comparing the drawer with the expected amount.
- Stock entries, losses, count corrections and adjustment history.
- A shopping list built from what was sold and not yet restocked.

**Management**
- Reports on revenue, gross profit, average sale, payment methods and busiest hours.
- A forecast of how much bread to buy, based on the same weekday over the last four weeks.
- Receipts on a thermal printer (Elgin i7), with second copies.

**Accessibility**
- Four font sizes, high contrast, focus highlighting and a built-in manual.

## Screens

| Payment | Reports |
|---|---|
| ![Payment screen calculating the change](docs/prints/pagamento.png) | ![Report for the last 30 days](docs/prints/relatorios.png) |
| **Daily bread** | **Customers and store credit** |
| ![Bread purchase forecast](docs/prints/pao-do-dia.png) | ![Customer list with credit limit and debt](docs/prints/clientes-fiado.png) |
| **Stock** | **Shopping list** |
| ![Product list and stock](docs/prints/estoque.png) | ![Products to restock and estimated cost](docs/prints/lista-de-compras.png) |

<details>
<summary>Main screen</summary>

![Main screen with shortcuts and the open register](docs/prints/tela-principal.png)

</details>

## Tech stack

| Part | Tools |
|---|---|
| Application | Java (JDK 21), JavaFX 21, FXML and CSS |
| Database | MySQL 8.4, JDBC, HikariCP, Flyway |
| Tests and build | JUnit 5, Maven |
| Distribution | jlink, jpackage, Inno Setup |

## Architecture

```mermaid
flowchart LR
    V[FXML screens] --> C[Controllers]
    C --> S[Services<br/>coordination]
    S --> D[DAOs<br/>interfaces]
    D --> J[JDBC<br/>implementations]
    J --> B[(MySQL)]
    S --> I[Printing<br/>separate process]
```

```text
src/main/java/com/casarural/sistemapdv
├── controller       screens and events
├── services         business operations and printing
├── model/entities   entities, rules and enums
├── model/dao        data access interfaces
│   └── impl         JDBC implementations
├── db               connection, transactions and migration
└── util             money, theme, alerts
```

### Key decisions

- **A sale saves everything or nothing.** Order, items, stock and payments share one transaction, with row locks (`SELECT ... FOR UPDATE`) where operations compete. If the connection drops during the commit, the system says the result is uncertain and never retries the write on its own.
- **Retrying does not duplicate.** Each stock entry carries its own identifier, so sending it again does not add it twice. The database itself prevents two open registers.
- **A printer failure does not undo the sale.** Printing runs in a separate process with a deadline, and a second copy is available from the history.
- **Past profit does not change.** The product cost is copied into each sale, so updating a cost today does not alter old reports.
- **Two database users.** The program uses one that can only read and write data. Creating and changing tables takes another, used only during installation and updates.
- **Protected PIN.** It is stored as a salted PBKDF2 hash, and repeated mistakes increase the waiting time.
- **Optional events for a mobile app.** Sales and credit payments can be written to an outbox table in the same transaction, so an external service can send notifications. Off by default.

## Running it

You need **JDK 21** and **MySQL 8.4**. The commands are for PowerShell, in the project folder. Maven is included (`mvnw`).

**1. Create the database and the two users** (in MySQL, as `root`, with your own passwords):

```sql
CREATE DATABASE casarural;

CREATE USER 'pdv_app'@'localhost' IDENTIFIED BY 'app-password';
GRANT SELECT, INSERT, UPDATE, DELETE ON casarural.* TO 'pdv_app'@'localhost';

CREATE USER 'pdv_migracao'@'localhost' IDENTIFIED BY 'migration-password';
GRANT ALL PRIVILEGES ON casarural.* TO 'pdv_migracao'@'localhost';
```

**2. Copy the configuration files** and fill in the passwords you chose. Both files are ignored by git.

```powershell
Copy-Item config\db.properties.exemplo config\db.properties
Copy-Item config\migracao.properties.exemplo config\migracao.properties
```

**3. Create the tables:**

```powershell
.\mvnw.cmd compile dependency:copy-dependencies
java -cp "target/classes;target/dependency/*" com.casarural.sistemapdv.db.MigracaoBanco config\db.properties config\migracao.properties
```

**4. Open the system:**

```powershell
$env:PDV_IMPRESSAO_MODO = "previa"   # previews the receipt instead of printing it
.\mvnw.cmd javafx:run
```

The first time, open the register with `F6` and add products with `F2`. French bread is already there, under code `1`.

## Tests

```powershell
.\mvnw.cmd test
```

More than 400 automated tests cover money calculations, store credit rules, exchanges, the cash register, stock, printing and database failures. MySQL does not need to be running.

## Installer

```powershell
powershell -ExecutionPolicy Bypass -File instalador\gerar-instalador.ps1
```

It produces a single `.exe` that installs, offline, the program with its own Java, MySQL as a Windows service and automatic backup. System passwords are generated during installation, and updates keep the data.

Requirements and steps are in [instalador/LEIA-ME.txt](instalador/LEIA-ME.txt) (in Portuguese).

## More documentation

- [Architecture and flows](docs/ARCHITECTURE.md)

In Portuguese:

- [Installation, updates and troubleshooting](instalador/LEIA-ME.txt)
- [Backup and restore](config/backup/LEIA-ME.txt)
- [Receipt printing](config/impressao/LEIA-ME.md)
- [User manual](src/main/resources/com/casarural/sistemapdv/ajuda/manual.txt)

## Author

Built by **Pedro Augusto**: [portfolio](https://peugusto.vercel.app/) · [GitHub](https://github.com/peugusto)
