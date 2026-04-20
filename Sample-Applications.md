# Sample Applications

Practical examples using the Portfolio Manager Wrapper.

## Table of Contents

- [Basic Usage](#basic-usage)
- [Inventory Management](#inventory-management)
- [Portfolio Tracking](#portfolio-tracking)
- [Multi-Portfolio Setup](#multi-portfolio-setup)
- [Async Operations](#async-operations)
- [Export and Backup](#export-and-backup)
- [Error Handling](#error-handling)

---

## Basic Usage

### Quick Start

```python
from portfolio_manager_wrapper import PortfolioManager_API

# Simple transaction
with PortfolioManager_API() as api:
    api.create_transaction(
        name="Steel Bars",
        cost=50.00,
        qty=100,
        cost_units="USD",
        direction="in",
        counterpart_id="supplier_a"
    )
```

### With Authentication

```python
from portfolio_manager_wrapper import PortfolioManager_API

# Explicit credentials
with PortfolioManager_API(
    host="localhost",
    port=8000,
    username="admin",
    password="admin"
) as api:
    transactions = api.get_transactions(limit=10)
    print(f"Found {len(transactions)} transactions")
```

---

## Inventory Management

### Stock In/Out Tracking

```python
from portfolio_manager_wrapper import PortfolioManager_API
from datetime import datetime

class InventoryManager:
    def __init__(self):
        self.api = PortfolioManager_API()
        self.api.connect()
    
    def receive_stock(self, item_name, qty, cost_per_unit, supplier):
        """Record incoming stock"""
        result = self.api.create_transaction(
            name=item_name,
            cost=cost_per_unit,
            qty=qty,
            cost_units="USD",
            direction="in",
            counterpart_id=supplier,
            notes=f"Received on {datetime.now().isoformat()}"
        )
        return result["id"]
    
    def ship_stock(self, item_name, qty, cost_per_unit, customer):
        """Record outgoing stock"""
        # Check if we have enough inventory
        holding = self.api.get_holding(item_name)
        if holding["current_balance"] < qty:
            raise ValueError(f"Insufficient stock: {holding['current_balance']} available")
        
        result = self.api.create_transaction(
            name=item_name,
            cost=cost_per_unit,
            qty=qty,
            cost_units="USD",
            direction="out",
            counterpart_id=customer,
            notes=f"Shipped on {datetime.now().isoformat()}"
        )
        return result["id"]
    
    def get_low_stock_items(self, threshold=10):
        """Find items below threshold"""
        holdings = self.api.get_holdings()
        return [h for h in holdings if h["current_balance"] < threshold]
    
    def get_supplier_history(self, supplier_id):
        """Get transaction history with supplier"""
        return self.api.get_counterpart_history(supplier_id)
    
    def close(self):
        self.api.disconnect()

# Usage
manager = InventoryManager()

# Receive new stock
txn_id = manager.receive_stock(
    item_name="Steel Bars",
    qty=100,
    cost_per_unit=50.00,
    supplier="metal_supplier_001"
)
print(f"Received stock, transaction ID: {txn_id}")

# Check current inventory
holding = manager.api.get_holding("Steel Bars")
print(f"Current balance: {holding['current_balance']}")

# Ship to customer
ship_id = manager.ship_stock(
    item_name="Steel Bars",
    qty=25,
    cost_per_unit=75.00,  # Selling price
    customer="construction_corp"
)
print(f"Shipped stock, transaction ID: {ship_id}")

# Find low stock items
low_stock = manager.get_low_stock_items(threshold=20)
print(f"Low stock items: {[h['name'] for h in low_stock]}")

manager.close()
```

---

## Portfolio Tracking

### Track Investment Portfolio

```python
from portfolio_manager_wrapper import PortfolioManager_API
from decimal import Decimal

class InvestmentPortfolio:
    def __init__(self, portfolio_name="investments"):
        self.api = PortfolioManager_API()
        self.api.connect()
        self.api.set_default_portfolio(portfolio_name)
    
    def buy_asset(self, symbol, quantity, price_per_unit, exchange):
        """Record asset purchase"""
        return self.api.create_transaction(
            name=symbol,
            cost=price_per_unit,
            qty=quantity,
            cost_units="USD",
            direction="in",
            counterpart_id=exchange,
            notes=f"Buy order executed"
        )
    
    def sell_asset(self, symbol, quantity, price_per_unit, exchange):
        """Record asset sale"""
        return self.api.create_transaction(
            name=symbol,
            cost=price_per_unit,
            qty=quantity,
            cost_units="USD",
            direction="out",
            counterpart_id=exchange,
            notes=f"Sell order executed"
        )
    
    def get_position(self, symbol):
        """Get current position for asset"""
        try:
            return self.api.get_holding(symbol)
        except Exception:
            return None
    
    def get_all_positions(self):
        """Get all portfolio positions"""
        return self.api.get_holdings()
    
    def get_portfolio_value(self):
        """Get total portfolio value"""
        summary = self.api.get_portfolio_summary()
        return summary["total_value_in_portfolio"]
    
    def close(self):
        self.api.disconnect()

# Usage
portfolio = InvestmentPortfolio(portfolio_name="crypto")

# Buy Bitcoin
portfolio.buy_asset(
    symbol="BTC",
    quantity=0.5,
    price_per_unit=50000.00,
    exchange="coinbase"
)

# Buy Ethereum
portfolio.buy_asset(
    symbol="ETH",
    quantity=5.0,
    price_per_unit=3000.00,
    exchange="binance"
)

# Check positions
positions = portfolio.get_all_positions()
for pos in positions:
    print(f"{pos['name']}: {pos['current_balance']} units")

# Get total value
total = portfolio.get_portfolio_value()
print(f"Total portfolio value: ${total:,.2f}")

portfolio.close()
```

---

## Multi-Portfolio Setup

### Warehouse with Multiple Locations

```python
from portfolio_manager_wrapper import PortfolioManager_API

class WarehouseManager:
    def __init__(self):
        self.api = PortfolioManager_API()
        self.api.connect()
    
    def transfer_between_locations(self, item, qty, from_loc, to_loc, cost):
        """Transfer stock between warehouse locations"""
        # Remove from source
        self.api.create_transaction(
            name=item,
            cost=cost,
            qty=qty,
            cost_units="USD",
            direction="out",
            counterpart_id=f"transfer_to_{to_loc}",
            notes=f"Transfer to {to_loc}",
            portfolio=from_loc
        )
        
        # Add to destination
        self.api.create_transaction(
            name=item,
            cost=cost,
            qty=qty,
            cost_units="USD",
            direction="in",
            counterpart_id=f"transfer_from_{from_loc}",
            notes=f"Transfer from {from_loc}",
            portfolio=to_loc
        )
    
    def get_location_inventory(self, location):
        """Get inventory for specific location"""
        return self.api.get_holdings(portfolio=location)
    
    def get_location_summary(self, location):
        """Get summary for location"""
        return self.api.get_portfolio_summary(portfolio=location)
    
    def close(self):
        self.api.disconnect()

# Usage
manager = WarehouseManager()

# Receive at warehouse A
manager.api.create_transaction(
    name="Laptops",
    cost=800.00,
    qty=50,
    cost_units="USD",
    direction="in",
    counterpart_id="dell_distributor",
    portfolio="warehouse_a"
)

# Transfer to warehouse B
manager.transfer_between_locations(
    item="Laptops",
    qty=20,
    from_loc="warehouse_a",
    to_loc="warehouse_b",
    cost=800.00
)

# Check inventories
inv_a = manager.get_location_inventory("warehouse_a")
inv_b = manager.get_location_inventory("warehouse_b")
print(f"Warehouse A: {sum(h['current_balance'] for h in inv_a)} items")
print(f"Warehouse B: {sum(h['current_balance'] for h in inv_b)} items")

manager.close()
```

---

## Async Operations

### Concurrent Operations

```python
import asyncio
from portfolio_manager_wrapper import PortfolioManager_API_Async

async def process_orders(orders):
    """Process multiple orders concurrently"""
    async with PortfolioManager_API_Async() as api:
        # Create all transactions concurrently
        tasks = [
            api.create_transaction(
                name=order["item"],
                cost=order["price"],
                qty=order["qty"],
                cost_units="USD",
                direction=order["direction"],
                counterpart_id=order["counterpart"]
            )
            for order in orders
        ]
        results = await asyncio.gather(*tasks)
        return results

async def get_multiple_holdings(symbols):
    """Get holdings for multiple symbols concurrently"""
    async with PortfolioManager_API_Async() as api:
        tasks = [api.get_holding(symbol) for symbol in symbols]
        return await asyncio.gather(*tasks)

# Usage
orders = [
    {"item": "BTC", "price": 50000, "qty": 0.1, "direction": "in", "counterpart": "exchange1"},
    {"item": "ETH", "price": 3000, "qty": 1.0, "direction": "in", "counterpart": "exchange2"},
    {"item": "SOL", "price": 100, "qty": 10.0, "direction": "in", "counterpart": "exchange3"},
]

results = asyncio.run(process_orders(orders))
print(f"Created {len(results)} transactions")

# Get multiple holdings
holdings = asyncio.run(get_multiple_holdings(["BTC", "ETH", "SOL"]))
for h in holdings:
    print(f"{h['name']}: {h['current_balance']}")
```

---

## Export and Backup

### Scheduled Backup

```python
from portfolio_manager_wrapper import PortfolioManager_API
from datetime import datetime
import os

class PortfolioBackup:
    def __init__(self, backup_dir="./backups"):
        self.api = PortfolioManager_API()
        self.api.connect()
        self.backup_dir = backup_dir
        os.makedirs(backup_dir, exist_ok=True)
    
    def backup_portfolio(self, portfolio=None):
        """Backup a portfolio to CSV"""
        timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
        portfolio_suffix = f"_{portfolio}" if portfolio else "_default"
        
        # Export transactions
        txn_path = os.path.join(
            self.backup_dir,
            f"transactions{portfolio_suffix}_{timestamp}.csv"
        )
        self.api.export_transactions(save_path=txn_path, portfolio=portfolio)
        
        # Export holdings
        holdings_path = os.path.join(
            self.backup_dir,
            f"holdings{portfolio_suffix}_{timestamp}.csv"
        )
        self.api.export_holdings(save_path=holdings_path, portfolio=portfolio)
        
        return txn_path, holdings_path
    
    def backup_all(self):
        """Backup all portfolios"""
        # Default portfolio
        self.backup_portfolio(None)
        
        # Get summary to find all portfolios
        summary = self.api.get_portfolio_summary()
        # Note: This example backs up default only
        # For multi-portfolio, iterate through configured portfolios
    
    def close(self):
        self.api.disconnect()

# Usage
backup = PortfolioBackup(backup_dir="./backups")
txn_file, holdings_file = backup.backup_portfolio()
print(f"Backed up to: {txn_file}, {holdings_file}")
backup.close()
```

---

## Error Handling

### Robust Operation Handler

```python
from portfolio_manager_wrapper import (
    PortfolioManager_API,
    AuthenticationError,
    ConnectionError,
    APIError,
    ValidationError
)
import time

class SafePortfolioClient:
    def __init__(self, max_retries=3):
        self.api = PortfolioManager_API()
        self.max_retries = max_retries
    
    def connect_with_retry(self):
        """Connect with retry logic"""
        for attempt in range(self.max_retries):
            try:
                self.api.connect()
                return True
            except ConnectionError as e:
                if attempt < self.max_retries - 1:
                    time.sleep(2 ** attempt)  # Exponential backoff
                else:
                    raise
    
    def safe_create_transaction(self, **kwargs):
        """Create transaction with error handling"""
        try:
            return self.api.create_transaction(**kwargs)
        except ValidationError as e:
            print(f"Invalid data: {e}")
            return None
        except APIError as e:
            if e.status_code == 401:
                print("Token expired, reconnecting...")
                self.api.disconnect()
                self.api.connect()
                # Retry once
                return self.api.create_transaction(**kwargs)
            raise
    
    def safe_get_holding(self, item_name):
        """Get holding with graceful handling"""
        try:
            return self.api.get_holding(item_name)
        except APIError as e:
            if e.status_code == 404:
                return {"name": item_name, "current_balance": 0}
            raise
    
    def close(self):
        self.api.disconnect()

# Usage
client = SafePortfolioClient()
client.connect_with_retry()

# Safe transaction creation
result = client.safe_create_transaction(
    name="TestItem",
    cost=100.00,
    qty=10,
    cost_units="USD",
    direction="in",
    counterpart_id="test"
)

if result:
    print(f"Created transaction: {result['id']}")

# Safe holding check
holding = client.safe_get_holding("UnknownItem")
print(f"Balance: {holding['current_balance']}")

client.close()
```

---

## Integration Examples

### Flask Web App Integration

```python
from flask import Flask, jsonify, request
from portfolio_manager_wrapper import PortfolioManager_API

app = Flask(__name__)

def get_api():
    """Factory for API client"""
    return PortfolioManager_API(
        host="localhost",
        port=8000,
        username="admin",
        password="admin"
    )

@app.route('/api/inventory', methods=['GET'])
def get_inventory():
    """Get current inventory"""
    with get_api() as api:
        holdings = api.get_holdings()
        return jsonify(holdings)

@app.route('/api/inventory/<item>', methods=['GET'])
def get_item(item):
    """Get specific item details"""
    with get_api() as api:
        try:
            holding = api.get_holding(item)
            return jsonify(holding)
        except Exception as e:
            return jsonify({"error": str(e)}), 404

@app.route('/api/transaction', methods=['POST'])
def create_transaction():
    """Create new transaction"""
    data = request.json
    with get_api() as api:
        try:
            result = api.create_transaction(**data)
            return jsonify(result), 201
        except ValidationError as e:
            return jsonify({"error": str(e)}), 400
```

---

## Tips

1. **Always use context managers** - They ensure proper cleanup
2. **Handle 401 errors gracefully** - Token may expire
3. **Use portfolio parameter** - For multi-tenant setups
4. **Check holdings before out transactions** - Prevent negative inventory
5. **Export regularly** - Keep backups of your data
