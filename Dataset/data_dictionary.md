# Data Dictionary — Supply Chain Dashboard

**File(s):** supply_chain_shipments.csv  
**Industry:** Logistics / Manufacturing

| Column | Type | Description | Example |
|---|---|---|---|
| ShipmentID | Text | Unique shipment identifier | SC-40233 |
| OrderDate | Date | Date the order was placed with the supplier | 2023-09-02 |
| Supplier / SupplierCountry | Text | Supplier name and origin country | — / China |
| Warehouse | Text | Receiving warehouse | Warehouse B - Texas |
| ProductCategory / ProductName | Text | Item category and name | Components / Circuit Boards |
| QuantityOrdered / QuantityReceived | Number | Units ordered vs. actually received | 3200 / 2984 |
| UnitCost | Currency | Cost per unit | 12.40 |
| LeadTimeDays | Number | Days from order to promised delivery | 18 |
| PromisedDeliveryDate / ActualDeliveryDate | Date | Committed vs. actual delivery date | 2023-09-20 / 2023-09-23 |
| DelayDays | Number | Days late (0 if on time) | 3 |
| ShippingMode | Text | Sea / Air / Road / Rail | Sea |
| TransportCost | Currency | Freight cost for the shipment | 1584.20 |
| DefectRatePct | Percent | Share of units failing QC | 1.85 |
| StockoutFlag | Text | Yes / No — shortfall large enough to cause a stockout risk | No |
