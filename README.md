# Coffee Shop Challenge

Coffee shop management system modelling customers, coffee items and orders with
Python classes. Enforces validation rules, maintains relationships between
objects and provides aggregate analysis.

## Features

### Customer

- Validates names as strings between 1 and 15 characters
- Tracks all orders placed by the customer
- Provides a list of unique coffees ordered

### Coffee

- Validates names as strings of at least 3 characters
- Enforces immutability of the name after creation
- Calculates total orders and average price

### Order

- Links customers to coffee items with prices validated between 1.0 and 10.0
- Enforces immutability of the price after creation
- Provides access to the related customer and coffee objects

### Aggregate

`most_aficionado` identifies which customer has spent the most on a given
coffee, returning `None` when no orders exist.

## Stack

Python, standard library only.

## Run locally

```bash
python3 -i debug.py
```
