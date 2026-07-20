# Power BI Measures

## YOY Indicator

**Table:** Calendar

```DAX
if([YOY Growth%]>=0,"▲ Growth","▼ Decline")
```

## Average Order Value

**Table:** ecommerce customers

```DAX
DIVIDE([Total Sales],[Total Orders])
```

## Total Customers

**Table:** ecommerce customers

```DAX
DISTINCTCOUNT('ecommerce customers'[customer_id])
```

## Total Orders

**Table:** ecommerce orders

```DAX
COUNT('ecommerce orders'[order_id])
```

## Total Sales

**Table:** ecommerce orders

```DAX
SUM('ecommerce orders'[total_amount])
```

## MTD Sales

**Table:** ecommerce ordersdetail

```DAX
TOTALMTD([Product Sales],'Calendar'[Date])
```

## Product Sales

**Table:** ecommerce ordersdetail

```DAX
sumx('ecommerce ordersdetail', 'ecommerce ordersdetail'[quantity]*'ecommerce ordersdetail'[price_per_unit])
```

## PY Sales

**Table:** ecommerce ordersdetail

```DAX
CALCULATE([Product Sales],SAMEPERIODLASTYEAR('Calendar'[Date]))
```

## YOY Growth%

**Table:** ecommerce ordersdetail

```DAX
DIVIDE([YTD Sales]-[PY Sales],[PY Sales],0)
```

## YTD Sales

**Table:** ecommerce ordersdetail

```DAX
TOTALYTD([Product Sales],'Calendar'[Date])
```

