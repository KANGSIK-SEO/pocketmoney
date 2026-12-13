# 💰 My Own Allowance Ledger (pocketmoney)

> **"A small service isn't defined by how many features it has, but by having a structure where data stays safe and maintainable even in exceptional situations."**

`pocketmoney` is a highly reliable, file I/O-based console household ledger application implemented using only the Python 3.10+ standard library.
It provides a complete architecture with income/expense CRUD, conditional search, monthly statistics and budget-overrun warnings, category integrity management, CSV import/export, as well as **generator-based reverse streaming**, **atomic file-replacement transactions**, **decorator-based separation of concerns**, and **CJK-width-corrected console table alignment**.

---

## 📑 Table of Contents
1. [System Architecture and Module Composition](#-system-architecture-and-module-composition)
2. [Storage File Location and Format Specification](#-storage-file-location-and-format-specification)
3. [Core Technical Design and Principles](#-core-technical-design-and-principles)
   - [1) yield-based Generator Streaming](#1-yield-based-generator-streaming)
   - [2) Decorator-based Common Concern Separation](#2-decorator-based-common-concern-separation)
   - [3) Guaranteeing File I/O Atomicity](#3-guaranteeing-file-io-atomicity)
   - [4) Strict Type Hints and Input Validation Contracts](#4-strict-type-hints-and-input-validation-contracts)
4. [Command Usage and Execution Examples by Feature](#-command-usage-and-execution-examples-by-feature)
   - [1. add (Add a Transaction - Interactive)](#1-add-add-a-transaction---interactive)
   - [2. list (View Transaction List - Streaming)](#2-list-view-transaction-list---streaming)
   - [3. search (Search Transactions by Condition)](#3-search-search-transactions-by-condition)
   - [4. summary (Monthly Summary and Budget Monitoring)](#4-summary-monthly-summary-and-budget-monitoring)
   - [5. budget (Set/View Monthly Budget)](#5-budget-setview-monthly-budget)
   - [6. category (Category Management and Referential Integrity)](#6-category-category-management-and-referential-integrity)
   - [7. update (Edit a Transaction - Option/Interactive Hybrid)](#7-update-edit-a-transaction---optioninteractive-hybrid)
   - [8. delete (Delete a Transaction - Atomic Removal)](#8-delete-delete-a-transaction---atomic-removal)
   - [9. import / export (CSV Input/Output)](#9-import--export-csv-inputoutput)
5. [Bonus Features](#-bonus-features)
   - [Backup](#backup)
   - [Automatic Generation of Monthly Recurring Entries (recurring)](#automatic-generation-of-monthly-recurring-entries-recurring)
   - [Korean-width-corrected Table Formatter (--table)](#korean-width-corrected-table-formatter---table)
6. [CSV Import / Export Specification](#-csv-import--export-specification)
7. [How to Run Tests](#-how-to-run-tests)

---

## 🏛 System Architecture and Module Composition

This application strictly follows a Layered Architecture, clearly isolating responsibilities.

```
pocketmoney/
├── budget_app/
│   ├── __init__.py          # 패키지 메타데이터
│   ├── __main__.py          # python -m budget_app 실행 진입점
│   ├── models.py            # 데이터 모델 (Transaction, Category, Budget, RecurringRule)
│   ├── storage.py           # 파일 영구 저장소 및 제너레이터 스트리밍 I/O
│   ├── service.py           # 핵심 비즈니스 로직 및 유효성 검증 계층
│   ├── cli.py               # argparse 기반 CLI 디스패처 및 대화형 UX
│   ├── decorators.py        # 예외 처리, 시간 측정, 감사 로깅 데코레이터
│   ├── formatters.py        # 터미널 한글 CJK 문자 폭 계산 및 테이블 포맷터
│   └── exceptions.py        # 원인 및 해결 힌트가 포함된 도메인 커스텀 예외
├── tests/                   # unittest 표준 테스트 스위트 (100% 통과)
│   ├── test_models.py
│   ├── test_storage.py
│   ├── test_service.py
│   ├── test_decorators.py
│   ├── test_formatters.py
│   └── test_cli.py
└── data/                    # 영구 저장 파일 디렉터리 (기본값: ./data)
    ├── transactions.jsonl   # 거래 내역 데이터 (JSONL)
    ├── categories.jsonl     # 등록된 카테고리 데이터 (JSONL)
    ├── budgets.jsonl        # 월별 예산 데이터 (JSONL)
    └── recurring.jsonl      # 반복 거래 규칙 데이터 (JSONL)
```

### Responsibilities of Each Layer
- **CLI (`cli.py`)**: Handles user argument parsing (`argparse`), interactive prompts (`input()`), output formatting, and calling business services.
- **Service (`service.py`)**: Oversees domain rules such as transaction CRUD, search condition filtering, monthly settlement, category referential-integrity validation, and CSV import/export.
- **Storage (`storage.py`)**: Automatically creates directories/files, streams and parses JSONL files (`yield`), and performs atomic writes (`os.replace`) via temporary files.
- **Models (`models.py`)**: Defines `dataclass`-based immutable/validated entities and provides serialization/deserialization methods.
- **Decorators (`decorators.py`)**: Intercepts errors at the CLI entry point (preventing stack traces, printing user hints, returning appropriate exit codes) and measures performance.

---

## 📂 Storage File Location and Format Specification

Data is stored separately in **JSONL (JSON Lines)** format so it persists permanently even after the program ends.

| File Name | Default Path | Storage Format | Description |
| :--- | :--- | :--- | :--- |
| **`transactions.jsonl`** | `./data/transactions.jsonl` | JSONL | Individual transaction records (ID, date, type, category, amount, memo, tags) |
| **`categories.jsonl`** | `./data/categories.jsonl` | JSONL | List of categories registered in the system (default categories are auto-initialized) |
| **`budgets.jsonl`** | `./data/budgets.jsonl` | JSONL | Spending budget limits by year-month (`YYYY-MM`) |
| **`recurring.jsonl`** | `./data/recurring.jsonl` | JSONL | [Bonus] Rules for recurring transactions that occur monthly |

- The default storage location is `./data`, and it can be changed to any directory via the `--data-dir <path>` option.
- On first run, if the storage files don't exist, the necessary directories and files are automatically created, and if the category file is empty, essential default categories (`food`, `transport`, `rent`, `salary`, `식비`, `교통`, etc.) are auto-initialized (**Option A adopted**).

---

## 💡 Core Technical Design and Principles

### 1) yield-based Generator Streaming
- **Rationale**: Loading a large file (hundreds of thousands to millions of lines) into memory all at once with `f.readlines()` or `json.load()` causes O(N) memory blowup and unnecessary I/O latency.
- **How it works**:
  - `reverse_readline()` in `storage.py` searches backward from the end (EOF) of the file in 64KB blocks, decoding line by line based on newlines (`\n`) and emitting them via `yield`.
  - `list` and `search`, which need to view records in most-recent-first order, consume only the required number (`--limit N`) from the stream and stop immediately, guaranteeing **O(1) memory complexity** and millisecond-level response time regardless of the data file's size.

### 2) Decorator-based Common Concern Separation
- **`@handle_cli_errors`**: Applied to every CLI execution function to catch `BudgetAppException` and `KeyboardInterrupt`.
  - Instead of exposing an ugly Python stack trace to the user, it prints a cleaned-up `[Error]` message along with a `[Hint]` guide to resolve it.
  - It clearly returns `exit code 0` on normal termination, `exit code 1` on domain/validation errors, and `exit code 130` on user interruption.
- **`@measure_time`**: When the `--verbose` flag is enabled, it measures execution elapsed time in microseconds/milliseconds, letting you check for performance bottlenecks.

### 3) Guaranteeing File I/O Atomicity
- **Problem**: In a file-based store, if the process is forcibly terminated while directly overwriting the target file during an `update` or `delete`, the file can become corrupted or end up empty, causing critical data loss.
- **Solution (`atomic_write_jsonl`)**:
  1. Create a temporary file with `tempfile.mkstemp` in the same directory as the target file.
  2. Write all the new data to the temporary file, then call `f.flush()` and `os.fsync(f.fileno())` to force the OS buffer to sync to disk.
  3. Call the POSIX atomic operation `os.replace(temp_path, target_path)` to safely update the original file with a single inode swap.

### 4) Strict Type Hints and Input Validation Contracts
- Standard type hints such as `Optional`, `List`, `Iterator`, `Dict`, and `Tuple` are applied comprehensively to function parameters and return values.
- At the data creation stage (`models.py`), date regex and calendar-day validation (`validate_date_string`), positive integer validation (`validate_positive_amount`), and transaction type validation (`validate_transaction_type`) are enforced up front, completely blocking invalid data from entering the domain.

---

## 🚀 Command Usage and Execution Examples by Feature

All commands use the Linux-standard `--` options, and detailed help is available via `--help`.

```bash
python -m budget_app --help
```

### 1. add (Add a Transaction - Interactive)
Input is taken sequentially through prompts; on invalid input, the cause and a hint are provided to guide you toward entering a correct value.

```bash
$ python -m budget_app add
날짜(YYYY-MM-DD): 2024-01-15
타입(income/expense): expense
카테고리: food
금액(양수): 15000
메모(선택): 점심
태그(쉼표로 구분, 없으면 엔터): meal
[저장 완료] id=TX-000001
```

> **Non-interactive option mode supported**: For running automation scripts, you can also pass options directly:
> `python -m budget_app add --date 2024-01-15 --type expense --category food --amount 15000 --memo 점심`

### 2. list (View Transaction List - Streaming)
Streams output in reverse order, starting from the most recent transaction.

```bash
$ python -m budget_app list --limit 3
TX-000003 | 2024-01-15 | expense | food    | 15000 | 점심 | meal
TX-000002 | 2024-01-14 | income  | salary  | 3000000 | |
TX-000001 | 2024-01-12 | expense | transport | 20000 | |
```

> Passing the `--table` option prints a neatly aligned console table.

### 3. search (Search Transactions by Condition)
Supports multi-condition search by period, category, income/expense type, memo keyword, tags, and more.

```bash
$ python -m budget_app search --category food --from 2024-01-01 --to 2024-01-31
TX-000003 | 2024-01-15 | expense | food    | 15000 | 점심 | meal
```

### 4. summary (Monthly Summary and Budget Monitoring)
Aggregates total income, total expense, balance, and the top N spending categories for a given year-month. If a budget is set, it shows the usage rate and an overrun warning.

```bash
$ python -m budget_app summary --month 2024-01 --top 3
총 수입: 3000000원
총 지출: 215000원
잔액: 2785000원
예산: 500000원 (사용률 43.0%)

지출 TOP 3
1) rent 150000원
2) food 45000원
3) transport 20000원
```

If the budget is exceeded, a clear warning like the following is also printed:
```
[경고] 예산을 15,000원 초과했습니다! (사용률 107.5%)
```

### 5. budget (Set/View Monthly Budget)
Permanently stores the spending budget limit for a specific month.

```bash
$ python -m budget_app budget set --month 2024-01 --amount 500000
[저장 완료] 2024-01 예산 500000원

$ python -m budget_app budget list
+---------+-------------+---------------------+
|  연월   |  예산 금액  |      등록일시       |
+---------+-------------+---------------------+
| 2024-01 |   500,000원 | 2024-01-10T10:00:00 |
+---------+-------------+---------------------+
```

### 6. category (Category Management and Referential Integrity)
Supports adding, listing, and removing categories.
**Referential integrity guaranteed**: Attempting to delete a category that is still in use by existing transactions blocks the deletion, or requires the `--replace` option to bulk-replace it.

```bash
# Add a category
$ python -m budget_app category add food
[저장 완료] category=food

# List categories
$ python -m budget_app category list
- food
- transport
- rent

# Attempting to delete a category in use (protected)
$ python -m budget_app category remove food
[오류] 카테고리 'food'은(는) 현재 5건의 거래 내역에서 사용 중입니다.
[힌트] 해당 거래들을 먼저 수정/삭제하거나, --replace <새카테고리> 옵션을 사용해 대체하세요.

# Safe deletion by specifying a replacement category
$ python -m budget_app category remove food --replace etc
[삭제 완료] category=food (기존 거래는 'etc'(으)로 대체 반영됨)
```

### 7. update (Edit a Transaction - Option/Interactive Hybrid)
This application adopts **option-based editing** as the default standard per the requirements, while flexibly supporting an **interactive field re-entry mode** when a field argument is omitted.

```bash
# Option-based editing
$ python -m budget_app update --id TX-000001 --amount 18000 --memo "점심(특식)"
[수정 완료] id=TX-000001 | 2024-01-15 | expense | food | 18000원
```

### 8. delete (Delete a Transaction - Atomic Removal)
Safely and atomically deletes a transaction by specifying its ID.

```bash
$ python -m budget_app delete --id TX-000001
[삭제 완료] id=TX-000001 거래가 정상적으로 삭제되었습니다.
```

### 9. import / export (CSV Input/Output)

```bash
# Bulk-import transaction records from CSV
$ python -m budget_app import --from sample.csv
[완료] imported=5, skipped=0

# Conditional CSV export (a specific month or period is required)
$ python -m budget_app export --out export_2024_01.csv --month 2024-01
[완료] export_2024_01.csv (12 records)

$ python -m budget_app export --out export_range.csv --from 2024-01-01 --to 2024-01-15
[완료] export_range.csv (8 records)
```

---

## 🎁 Bonus Features

### Backup
For operational stability, the entire current data directory (`transactions`, `categories`, `budgets`, etc.) is safely backed up into a timestamp-based ZIP archive.

```bash
$ python -m budget_app backup
[완료] 백업 파일 생성: /path/to/backups/pocketmoney_backup_20261019_211500.zip
```

### Automatic Generation of Monthly Recurring Entries (recurring)
Register items that occur regularly every month, such as salary, rent, and phone bills, and have them automatically generated in bulk for a specified month. Leap years and end-of-month dates (28, 29, 30, 31) are safely clamped.

```bash
# Register a recurring rule
$ python -m budget_app recurring add --name "월세" --type expense --day 25 --amount 500000 --category rent --memo "매월 월세"
[저장 완료] id=REC-0001 name=월세 (매월 25일 500000원)

# List recurring rules
$ python -m budget_app recurring list

# Apply automatic generation for a specified month
$ python -m budget_app recurring apply --month 2024-02
[완료] 2024-02 월에 1건의 반복 거래가 자동 등록되었습니다.
```

### Korean-width-corrected Table Formatter (--table)
Using `unicodedata.east_asian_width` with no external dependencies, the width of 2-byte full-width Korean characters is calculated precisely so the table aligns perfectly without being skewed.

```bash
$ python -m budget_app list --table
+-----------+------------+---------+-----------+-------------+--------+--------+
|    ID     |    날짜    |  타입   | 카테고리  |    금액     |  메모  |  태그  |
+-----------+------------+---------+-----------+-------------+--------+--------+
| TX-000002 | 2024-01-15 | expense | 식비      |    15,000원 | 점심   | 외식   |
| TX-000001 | 2024-01-10 | income  | 급여      | 3,000,000원 | 1월급여 | 월급   |
+-----------+------------+---------+-----------+-------------+--------+--------+
```

---

## 📊 CSV Import / Export Specification

`import` and `export` fully comply with the following fixed minimum schema (UTF-8, header included).

| Column | Required | Type | Description and Example |
| :--- | :---: | :--- | :--- |
| **`date`** | **Y** | String | Transaction date (`YYYY-MM-DD`, e.g. `2024-01-15`) |
| **`type`** | **Y** | String | Transaction type (`income` or `expense`) |
| **`category`** | **Y** | String | Registered category name (unregistered categories are auto-registered on import) |
| **`amount`** | **Y** | Integer | A positive integer greater than 0 (e.g. `15000`) |
| **`memo`** | N | String | Transaction memo/description |
| **`tags`** | N | String | A list of tags separated by commas (`,`) (e.g. `점심,외식`) |

---

## 🧪 How to Run Tests

This project is built on Python's standard `unittest` library, with **a total of 37 unit/integration tests** covering model validation, storage atomicity/streaming, service logic, decorators, formatters, and CLI integration tests.

```bash
# Run all tests
python3 -m unittest discover tests -v
```

Execution result:
```
Ran 37 tests in 0.048s
OK
```
This confirms that all tests pass immediately without errors.
