# SistemaPDV: architecture and flows

How the system is built and why, told in the STAR format. To install and run it, see the [README](../README.md).

- [Situation](#situation)
- [Task](#task)
- [Action](#action)
  - [Architecture](#architecture) · [Layers](#layers) · [Database](#database)
  - Flows: [startup](#1-startup) · [sale](#2-sale) · [store credit](#3-store-credit-payment) · [suspended cart](#4-suspended-cart) · [exchange and cancellation](#5-exchange-and-cancellation) · [cash register](#6-cash-register) · [stock](#7-stock-entry) · [printing](#8-printing)
  - [When something goes wrong](#when-something-goes-wrong)
- [Result](#result)
- [Known limits](#known-limits)

> Class, table and state names in the code are partly in Portuguese. The main ones: *venda* = sale, *pedido* = order, *caixa* = cash register, *estoque* = stock, *fiado* = store credit, a tab the customer pays later.

## Situation

Casa Rural is a neighborhood grocery store that runs on paper. Sales, stock and customer tabs are written down by hand.

The store has one counter, one Windows computer and nobody technical on site. The people using the system are busy serving customers, so it had to be simple to operate and hard to break.

## Task

Build a point of sale system that replaces the paper, with these requirements:

- **Keep selling without internet.**
- **Never lose or duplicate money records**, even if the power, the database or the printer fails in the middle of a sale.
- **Handle store credit (*fiado*)**, with limits, overdue blocking and partial payments.
- **Be usable without training**, mostly from the keyboard, with messages that say what to do next.
- **Install and update easily**, without setting up Java or a database by hand.

## Action

### Architecture

I built a **layered desktop application**. The program and the database run on the same computer, so selling does not depend on a network.

```mermaid
flowchart TB
    subgraph PC["Store computer"]
        subgraph APP["SistemaPDV (JavaFX)"]
            T["Screens and controllers"] --> S["Services"]
            S --> D["DAOs"]
        end
        D -->|JDBC| B[("MySQL 8.4<br/>Windows service")]
        S -->|receipt| P["Printing process"]
        K["Scheduled backup"] -->|reads| B
    end
    P --> I["Thermal printer"]
    K -.->|optional, encrypted| N["Cloud folder"]
    B -.->|events, optional| X["External<br/>notification service"]
```

A separate server would add more parts that can fail without solving any problem the store has.

### Layers

Each layer talks to the one below it. No screen runs SQL.

| Layer | Package | Responsibility | Example |
|---|---|---|---|
| Screen | `resources/.../view` | Appearance, in FXML and CSS | `pdv.fxml` |
| Controller | `controller` | Reacts to clicks and keys, shows messages | `PDVController` |
| Service | `services` | Validates and coordinates the operation | `OrderService` |
| Domain | `model/entities` | Data and pure rules, no database or screen | `RegraFiado`, `RegraTroca` |
| DAO | `model/dao` | Data access interface | `OrderDao` |
| JDBC | `model/dao/impl` | SQL and transactions | `OrderDaoJdbc` |
| Infrastructure | `db`, `util`, `services/impressao` | Connection, migration, money, printing | `DB`, `Money` |

- **`DaoFactory` creates the DAOs**, and services only see the interface. Most services receive the DAO in the constructor, so tests can use a fake one instead of a database.
- **Business rules live in `Regra...` classes** (*regra* = rule), such as `RegraDesconto` for discounts. They are plain calculations and easy to test.
- **Money rules are checked again inside the transaction.** The screen may be out of date, so the database has the final word on credit limit and stock. That is why `OrderDaoJdbc` validates as well as saves.

#### Keeping the screen responsive

Database calls never run on the interface thread. `DaoFactory` wraps every DAO in a proxy (`BancoEmSegundoPlano`) that:

1. sends the call to another thread;
2. blocks new clicks until it finishes;
3. shows a "please wait" message if it takes longer than 180 ms;
4. returns the result, or the error, to the caller.

Controllers stay simple because they call a DAO like any other method. Blocking clicks also stops a double click from saving two sales.

### Database

Main tables:

```mermaid
erDiagram
    cliente |o--o{ pedido : "buys on credit"
    caixa |o--o{ pedido : "receives"
    pedido ||--o{ itempedido : "has"
    produto ||--o{ itempedido : "appears in"
    pedido ||--o{ pagamento : "is paid by"
    caixa |o--o{ pagamento : "records"
    caixa ||--o{ movimento_caixa : "cash in and out"
    produto ||--o{ compra_pao : "bread delivery"
    pedido |o--o{ venda_suspensa : "completes"
    venda_suspensa ||--o{ venda_suspensa_item : "has"
```

| Group | Tables |
|---|---|
| Sales | `pedido`, `itempedido`, `pagamento`, `venda_suspensa`, `venda_suspensa_item` |
| Returns and reversals | `devolucao_venda`, `devolucao_venda_forma`, `pagamento_estornado` |
| Store credit | `cliente`, `recebimento_fiado_pendente` |
| Cash register | `caixa`, `movimento_caixa` |
| Stock | `produto`, `entrada_estoque`, `ajuste_estoque`, `compra_pao` |
| Support | `configuracao`, `comprovante_impressao` |
| Optional integration | `push_event`, `push_device`, `push_delivery`, `app_user` |

- **One order can have many payments.** This is how split payments and tabs paid in parts work. The `origem` column separates what was paid at the sale from what came later.
- **Each item keeps a copy of its price and cost.** Changing a product does not change past sales.
- **Flyway versions the schema**, in files `V1` to `V26` of [`db-migrations`](../src/main/resources/db-migrations). Only the installer changes tables, with its own database user. The program just checks that the version is the expected one.

### 1. Startup

```mermaid
flowchart TD
    A["Double click on the icon"] --> B{"Already open?"}
    B -->|yes| C["Warns and exits"]
    B -->|no| D{"Did MySQL answer?"}
    D -->|no| E["Retries every 3 s,<br/>for up to 45 s"]
    E --> D
    D -->|yes| F{"Right schema version?"}
    F -->|no| G["Explains the problem<br/>and does not open"]
    F -->|yes| H["Loads font size and colors"]
    H --> J["Main screen"]
    E -->|time is up| G
```

The wait exists because the program may open before MySQL finishes starting with Windows. If the schema is wrong, it refuses to open rather than risk saving incomplete data.

### 2. Sale

```mermaid
sequenceDiagram
    actor O as Cashier
    participant P as PDVController
    participant G as PaymentController
    participant S as OrderService
    participant D as OrderDaoJdbc
    participant B as MySQL
    participant I as Printing

    O->>P: scans the products
    P->>B: looks up each code
    O->>P: Finish (F1)
    P->>B: checks that products are still active
    P->>G: opens the payment
    O->>G: enters methods and amounts
    G->>S: insert(order)
    S->>S: validates items, total and credit
    S->>D: insert(order)
    rect rgb(232, 245, 233)
        Note over D,B: a single transaction
        D->>B: locks the register opened today
        D->>B: checks products and, on credit, limit and overdue debt
        D->>B: saves order and items, lowers the stock
        D->>B: saves the payments
        D->>B: commit
    end
    D-->>G: sale saved
    G->>I: sends the receipt
    G-->>O: Sale completed
```

- **All or nothing.** If the third item is out of stock, the first two are undone as well.
- **Stock is lowered conditionally** (`UPDATE ... WHERE estoque >= quantity`), so the balance never goes negative.
- **Locks follow the same order** in sales and credit payments: first the register, then the customer and their orders. This keeps two operations from waiting on each other forever.
- **The receipt is sent only after the commit.** A printer failure never reopens the payment.

### 3. Store credit payment

The customer pays any amount, and the system applies it from the oldest purchase to the newest.

```mermaid
flowchart TD
    A["Cashier enters<br/>amount and method"] --> B["Locks register, customer<br/>and open purchases"]
    B --> C{"Is an earlier payment<br/>still unchecked?"}
    C -->|yes| D["Asks to check it first"]
    C -->|no| E{"More than the debt?"}
    E -->|yes| F["Refuses"]
    E -->|no| G["Pays the oldest purchase"]
    G --> H{"Any amount left?"}
    H -->|yes| G
    H -->|no| I["Commit"]
    I --> J["Receipt and message on screen"]
    J --> K["Payment marked as checked"]
```

**Example:** a customer owes R$ 30.00 from Monday and R$ 50.00 from Wednesday, and pays R$ 40.00. Monday is settled and R$ 40.00 remains from Wednesday.

The check protects against charging twice. Each payment saves a pending record in the same transaction, removed only after the cashier sees the result. If the program closes halfway, that customer's next payment is blocked until someone checks the history.

### 4. Suspended cart

Lets the cashier serve someone else while the first customer goes back for a forgotten item.

```mermaid
stateDiagram-v2
    [*] --> SUSPENSA: suspend (F3)
    SUSPENSA --> EM_USO: resume (F4)
    EM_USO --> SUSPENSA: suspend again
    EM_USO --> EM_PAGAMENTO: finish (F1)
    EM_PAGAMENTO --> EM_USO: back to cart
    EM_PAGAMENTO --> CONCLUIDA: sale saved
    EM_USO --> DESCARTADA: cancel
    CONCLUIDA --> [*]
    DESCARTADA --> [*]
```

States: `SUSPENSA` suspended, `EM_USO` in use, `EM_PAGAMENTO` in payment, `CONCLUIDA` completed, `DESCARTADA` discarded.

- A cart in use belongs to the session that resumed it, through a MySQL lock (`GET_LOCK`). If the program crashes, MySQL releases the lock and the cart returns to the list.
- If the crash happened during payment, the system asks the cashier to check the history before resuming.
- The cart is completed in the same transaction as the sale, so one cart cannot become two sales.

### 5. Exchange and cancellation

**Cancellation:** in one transaction, the system checks the original sale and the cash available in the drawer, returns to stock what was taken out, archives the payments and marks the order as `CANCELADO` (canceled). The sale stays in the history.

**Exchange:** a cancellation and a new sale in the same transaction.

1. The cart opens with the items of the old sale.
2. The cashier removes what is coming back and adds what is going out.
3. The amount already paid becomes credit, in the same payment method.
4. The customer pays the difference or gets the remainder back.
5. The old sale is canceled and points to the new one.

If the original sale changes while the exchange is open, the save is refused. If it belongs to another register, the refund is recorded in the one open now and the old closing stays untouched.

### 6. Cash register

```mermaid
flowchart LR
    A["Open with starting cash"] --> B["Sales and credit payments"]
    B --> C["Cash in or out"]
    C --> B
    B --> D["Close and count the drawer"]
    D --> E["Difference between<br/>counted and expected"]
```

```text
expected cash = starting cash
              + cash sales
              + credit payments received in cash
              + cash added
              − cash withdrawn
              − cash refunds for sales from other registers
```

There is no sale without an open register. If someone forgot to close yesterday's, it must be closed before selling today. The database itself guarantees a single open register at a time.

### 7. Stock entry

Each entry is created with a unique identifier (UUID), saved in `entrada_estoque` together with the stock increase.

If the database's answer is lost and the cashier tries again with the same data, the retry uses the same identifier. The database sees that the entry already exists and does not add it twice. The entry also reduces the shopping list.

### 8. Printing

```mermaid
flowchart LR
    A["Sale saved"] --> B["Builds and stores<br/>the receipt in the database"]
    B --> C["Queue"]
    C --> D["Separate process<br/>with a 30 s deadline"]
    D -->|ok| E["Printed"]
    D -->|error or timeout| F["Warns: do not redo the sale"]
    F --> G["Second copy from the history"]
```

A printer driver can hang, and a thread stuck in native code cannot be stopped safely. A separate process can be ended without taking the system down. The receipt is stored before it enters the queue, so a second copy repeats the original content.

### When something goes wrong

| Situation | What the system does |
|---|---|
| A rule is not met (stock, limit, closed register) | Undoes everything and explains why |
| Database is down | Gives up quickly: 3 s to connect, 8 s per query |
| Connection drops during the commit | Says the result is **uncertain** and asks to check the history |
| Printer fails | Keeps the sale and offers a second copy |
| Unexpected error | Writes the details to the log and shows a simple message |

The commit case is the hardest one. When the connection drops at that moment, there is no way to know whether the database saved the sale. Saying "error, try again" could duplicate it. So the system throws `ResultadoTransacaoIncertoException` (uncertain transaction result), never retries a write on its own, and tells the cashier what to check.

## Result

- **The system is being tested with the store**, the last step before it replaces paper for sales and stock.
- **Sales do not depend on the internet or on the printer.** Both can fail without losing a sale.
- **Uncertain results are handled explicitly**, instead of inviting the cashier to save the same sale twice.
- **Installation is a single file.** One offline Windows installer brings Java, MySQL and automatic backup.
- **More than 400 automated tests** cover money, store credit, exchanges, the cash register, stock, printing and database failures.

## Known limits

- **Built for one computer.** Only one register can be open at a time. Several counters would require rethinking that rule.
- **Controllers create their own services.** There is no dependency injection framework, and `OrderService` creates its own DAO. It works at this size, but object creation is spread out.
- **`OrderDaoJdbc` is large.** It handles sales, exchanges, cancellations and store credit, and is the first candidate to be split.
