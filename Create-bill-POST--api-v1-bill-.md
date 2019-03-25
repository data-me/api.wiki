```
{
  "quantity": FLOAT(1500.99),
  "tax": FLOAT(200.99),
  "total": FLOAT(1500.99),
  "status": CHOICE('PE'->PENDING, 'AC'->ACCEPTED, 'RE'->REJECTED),
  "contract": 1
}
```

What you'll receive:

```
{
    "message": "Successfully created new bill"
}
```