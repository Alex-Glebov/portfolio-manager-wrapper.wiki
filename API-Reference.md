# Portfolio Manager Wrapper - API Reference

Complete reference for the `PortfolioManager_API` and `PortfolioManager_API_Async` classes.

## Table of Contents

- [Configuration](#configuration)
- [Synchronous Client](#synchronous-client)
- [Asynchronous Client](#asynchronous-client)
- [Authentication](#authentication)
- [Transactions](#transactions)
- [Holdings](#holdings)
- [Portfolio Summary](#portfolio-summary)
- [Exports](#exports)
- [System Methods](#system-methods)
- [Error Handling](#error-handling)

---

## Configuration

Configuration priority (highest to lowest):
1. Constructor arguments
2. Environment variables
3. Config file (`PortfolioManager_API_Config.ini`)
4. Default values

### Environment Variables

```bash
export PORTFOLIO_MANAGER_HOST=localhost
export PORTFOLIO_MANAGER_PORT=8000
export PORTFOLIO_MANAGER_USER=admin
export PORTFOLIO_MANAGER_PASSWORD=your_password
```

### Config File Example

```ini
[connection]
host = localhost
port = 8000
timeout = 30
verify_ssl = true

[auth]
username = admin
; password = NOT recommended here - use env var instead

[logging]
level = INFO
file = portfolio_manager_wrapper.log

[token]
refresh_buffer = 60
```

---

## Synchronous Client

### Constructor

```python
from portfolio_manager_wrapper import PortfolioManager_API

api = PortfolioManager_API(
    config_path=None,      # Path to config file
    host=None,             # API server host
    port=None,             # API server port
    username=None,         # Login username
    password=None,         # Login password
    timeout=None,          # Request timeout (seconds)
    portfolio=None,        # Default portfolio
    auto_login=True        # Auto-login on first request
)
```

### Context Manager (Recommended)

```python
with PortfolioManager_API() as api:
    transactions = api.get_transactions()
    # Connection automatically closed on exit
```

### Manual Connection Management

```python
api = PortfolioManager_API()
api.connect()
# ... use api ...
api.disconnect()
```

---

## Asynchronous Client

### Constructor

```python
from portfolio_manager_wrapper import PortfolioManager_API_Async

api = PortfolioManager_API_Async(
    config_path=None,
    host=None,
    port=None,
    username=None,
    password=None,
    timeout=None,
    portfolio=None,
    auto_login=True
)
```

### Async Context Manager

```python
async with PortfolioManager_API_Async() as api:
    transactions = await api.get_transactions()
```

### Manual Async Connection

```python
api = PortfolioManager_API_Async()
await api.connect()
# ... use api ...
await api.disconnect()
```

---

## Authentication

### Auto-Login (Default)

```python
# First request automatically authenticates
transactions = api.get_transactions()  # Auto-login happens here
```

### Manual Login

```python
api = PortfolioManager_API(auto_login=False)
api.connect()  # Explicit login
```

### Check Connection Status

```python
if api.is_connected:
    print("Connected to API")

if api._token_manager.is_authenticated:
    print("Token is valid")
```

---

## Transactions

### Create Transaction

```python
result = api.create_transaction(
    name="Bitcoin",           # Item name
    cost=50000.00,            # Cost per unit
    qty=0.5,                  # Quantity
    cost_units="USD",         # Currency/unit type
    direction="in",           # "in" or "out"
    counterpart_id="exchange_a",  # Source/destination
    notes="Optional notes",   # Optional
    portfolio=None            # Optional: target portfolio
)

# Returns:
# {
#     "id": 123,
#     "name": "Bitcoin",
#     "cost": 50000.00,
#     "qty": 0.5,
#     "cost_units": "USD",
#     "direction": "in",
#     "counterpart_id": "exchange_a",
#     "total_value": 25000.00,  # Auto-calculated
#     "notes": "Optional notes",
#     "timestamp": "2026-04-20T10:30:00"
# }
```

### Get All Transactions

```python
transactions = api.get_transactions(
    name=None,                # Filter by name
    direction=None,           # Filter by direction ("in" or "out")
    counterpart_id=None,      # Filter by counterpart
    limit=100,                # Max results (1-1000)
    offset=0,                 # Pagination offset
    portfolio=None            # Optional: portfolio to query
)

# Returns list of transaction dicts
```

### Get Single Transaction

```python
transaction = api.get_transaction(transaction_id=123)

# Raises APIError with status_code=404 if not found
```

### Update Transaction

```python
result = api.update_transaction(
    transaction_id=123,
    updates={
        "notes": "Updated notes",
        "qty": 200
    },
    portfolio=None
)

# Raises APIError with status_code=404 if not found
```

### Delete Transaction

```python
success = api.delete_transaction(transaction_id=123)
# Returns True if deleted

# Raises APIError with status_code=404 if not found
```

---

## Holdings

### Get All Holdings

```python
holdings = api.get_holdings(
    name=None,                # Filter by specific item
    portfolio=None            # Optional: portfolio to query
)

# Returns list of holding dicts:
# [
#     {
#         "name": "Bitcoin",
#         "current_balance": 1.5,
#         "total_in": 2.0,
#         "total_out": 0.5,
#         "last_transaction_date": "2026-04-20T10:30:00"
#     }
# ]
```

### Get Specific Holding

```python
holding = api.get_holding(item_name="Bitcoin")

# Raises APIError with status_code=404 if not found
```

---

## Portfolio Summary

### Get Portfolio Summary

```python
summary = api.get_portfolio_summary(portfolio=None)

# Returns:
# {
#     "total_transactions": 150,
#     "total_unique_items": 25,
#     "total_value_in_portfolio": 1250000.00,
#     "items": [
#         {"name": "Bitcoin", "current_balance": 1.5, "value": 75000.00}
#     ]
# }
```

### Get Counterpart History

```python
history = api.get_counterpart_history(
    counterpart_id="supplier_a",
    portfolio=None
)

# Returns:
# {
#     "counterpart_id": "supplier_a",
#     "transaction_count": 45,
#     "total_quantity_in": 1000.0,
#     "total_quantity_out": 200.0,
#     "net_flow": 800.0,
#     "transactions": [...]
# }
```

---

## Exports

### Export Transactions

```python
# Get as bytes
csv_bytes = api.export_transactions(portfolio=None)

# Save to file
csv_bytes = api.export_transactions(
    save_path="/path/to/export.csv",
    portfolio=None
)
```

### Export Holdings

```python
# Get as bytes
csv_bytes = api.export_holdings(portfolio=None)

# Save to file
csv_bytes = api.export_holdings(
    save_path="/path/to/holdings.csv",
    portfolio=None
)
```

---

## System Methods

### Health Check

```python
health = api.health_check()

# Returns:
# {
#     "status": "healthy",
#     "timestamp": "2026-04-20T10:30:00Z",
#     "transactions_count": 150
# }
```

### Get Version

```python
version = api.get_version()

# Returns:
# {
#     "service": "Portfolio Manager API",
#     "version": "0.2.0",
#     "description": "...",
#     "auth_enabled": True
# }
```

---

## Error Handling

All business logic errors raise `PortfolioManagerError` subclasses:

```python
from portfolio_manager_wrapper import (
    PortfolioManagerError,
    AuthenticationError,
    ConnectionError,
    APIError,
    ValidationError
)

try:
    with PortfolioManager_API() as api:
        api.create_transaction(...)
except AuthenticationError as e:
    print(f"Login failed: {e.message}")
    print(f"Details: {e.details}")
except ConnectionError as e:
    print(f"Cannot connect: {e}")
except APIError as e:
    print(f"API error {e.status_code}: {e.response}")
except ValidationError as e:
    print(f"Invalid data: {e}")
```

---

## Properties

### Sync Client Properties

```python
api.is_connected           # bool: Connection status
api.base_url               # str: API base URL
api.current_portfolio      # Optional[str]: Default portfolio
```

### Set Default Portfolio

```python
api.set_default_portfolio("my_portfolio")
# Subsequent requests will use this portfolio
```
