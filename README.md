# Lab 13 – Design Patterns Demo

This C# console application demonstrates two design patterns:

- **Singleton Pattern:** `DatabaseConnection` provides a single shared instance through `GetInstance()`.
- **Facade Pattern:** `ATMFacade` provides a simple `WithdrawCash()` operation by coordinating account verification, balance checking, and cash dispensing.

## Project Structure

- `Account.cs` – verifies the account.
- `Balance.cs` – checks and displays the account balance.
- `ATM.cs` – simulates cash dispensing.
- `ATMFacade.cs` – coordinates the ATM operations.
- `DatabaseConnection.cs` – demonstrates the Singleton pattern.
- `Program.cs` – runs the ATM Facade demonstration.

## Run

Requires the .NET 9 SDK.

```bash
cd DesignPatternsDemo
dotnet run
```

Expected output:

```text
Account verified.
Balance checked: $500.00
Cash dispensed.
```
