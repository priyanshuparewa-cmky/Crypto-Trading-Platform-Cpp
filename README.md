# Crypto Trading Platform (C++ Order-Book Simulation)

An object-oriented C++ cryptocurrency exchange and order-book trading simulator (**MerkelRex**) capable of parsing historical market CSV data, matching bids/asks, managing multi-currency wallets, and simulating time-stepped order execution.

## Architecture

```text
CryptoTradingPlatform/
├── main.cpp             # Main entry point launching MerkelMain
├── MerkelMain.cpp/.h    # Interactive exchange CLI loop & command dispatch
├── OrderBook.cpp/.h     # Order matching, time-step queries, and market stats
├── OrderBookEntry.cpp/.h# Bid/Ask order data model and timestamp comparators
├── CSVReader.cpp/.h     # Historical order-book CSV parser (20200317.csv)
├── Wallet.cpp/.h        # Multi-currency balance, deposits, and order validation
├── main1.cpp            # Standalone single-file trading prototype
└── Makefile             # Build configuration
```

## Features

- Parses historical market order-book snapshots (`20200317.csv`)
- Displays market stats (high/low ask & bid spreads across trading pairs)
- Places ask and bid orders validated against wallet balances
- Simulates exchange order matching and advances market timeframes

## Build & Run

```bash
cd CryptoTradingPlatform
make
./merkelrex
```

Or compile directly with `g++`:

```bash
cd CryptoTradingPlatform
g++ -std=c++17 main.cpp MerkelMain.cpp OrderBook.cpp OrderBookEntry.cpp CSVReader.cpp Wallet.cpp -o merkelrex
./merkelrex
```
