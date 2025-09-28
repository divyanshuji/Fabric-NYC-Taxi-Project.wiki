Pipeline expression for **v_end_date** Set Variable activity

```
@addToTime(concat(variables('v_date'), '-01'),1,'Month')
```

