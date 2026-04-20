# Portfolio Manager Wrapper

Welcome to the Portfolio Manager Wrapper wiki!

## Overview

A Python wrapper for the Portfolio Manager API with both synchronous and asynchronous support.

## Features

- **Sync & Async**: Both `PortfolioManager_API` and `PortfolioManager_API_Async` classes
- **Auto Authentication**: Automatic login and token refresh
- **Context Managers**: Proper resource management with `with` and `async with`
- **Portfolio Support**: Multi-portfolio API with default portfolio setting
- **Error Handling**: Comprehensive exception hierarchy
- **Configurable**: Args > Environment variables > Config file > Defaults

## Quick Start

### Installation

```bash
pip install portfolio-manager-wrapper
```

### Basic Usage

```python
from portfolio_manager_wrapper import PortfolioManager_API

# Using context manager (recommended)
with PortfolioManager_API() as api:
    transactions = api.get_transactions(limit=10)
    for txn in transactions:
        print(f"{txn['name']}: {txn['qty']} {txn['cost_units']}")
```

### Async Usage

```python
import asyncio
from portfolio_manager_wrapper import PortfolioManager_API_Async

async def main():
    async with PortfolioManager_API_Async() as api:
        transactions = await api.get_transactions(limit=10)
        print(transactions)

asyncio.run(main())
```

## Documentation

- [API Reference](API-Reference) - Complete API documentation
- [Sample Applications](Sample-Applications) - Practical examples

## Links

- [GitHub Repository](https://github.com/Alex-Glebov/portfolio-manager-wrapper)
- [Portfolio Manager API](https://github.com/Alex-Glebov/portfolio-manager)

## Requirements

- Python 3.10+
- httpx 0.25+
- Portfolio Manager API 0.2.0+

## License

MIT
