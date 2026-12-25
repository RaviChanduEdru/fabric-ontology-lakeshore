# Descriptions: 12 entity types and 10 relationships

Everything typed in the video, in the same order. Copy a line and paste it into the same box in Fabric. After you type a synonym, or a key and a value, select the plus, so it is saved.

A child type gets the property descriptions of its parent, so for Store, DistributionCenter, FrozenProduct and PerishableProduct you only write the description of the type itself.

## 1. Location

- Description: Any physical site in the Lakeshore Retail network: a store or a distribution center. LocationType says which.
- Table: `network.location`
- Key: LocationId
- Synonyms: site
- Additional metadata: dataOwner = Store Operations

| Property | Description |
|---|---|
| LocationId | Unique ID of the site. Stores and distribution centers share this key. |
| LocationType | Kind of site: STORE is a retail store, DC is a distribution center. |
| Name | Display name of the site, for example Seattle Market. |
| Region | Sales region: West, Central or East. |
| City | City where the site is located. |
| StateProvince | Two-letter state code, for example WA. |
| Country | Two-letter country code. |
| PriorityTier | Store priority. Tier 1 is high priority. Blank for distribution centers. |
| OperatingStatus | Trading status of the site, for example OPEN. |
| SellingAreaSqFt | Store selling area in square feet. Blank for distribution centers. |
| StorageCapacityPallets | Storage capacity in pallets. Blank for stores. |
| Latitude | Latitude in decimal degrees. |
| Longitude | Longitude in decimal degrees. |

LocationType, additional metadata: allowedValues = STORE, DC

## 2. Store

- Description: A retail store. Distribution centers are excluded at the source. PriorityTier 'Tier 1' marks a high-priority store.
- Table: `network.store_mlv`
- Key: LocationId
- Parent: Location
- Synonyms: shop, branch
- Additional metadata: dataOwner = Store Operations; priorityDefinition = Tier 1 stores require same-day response

## 3. DistributionCenter

- Description: A regional distribution center that ships replenishment to stores.
- Table: `network.distribution_center_mlv`
- Key: LocationId
- Parent: Location
- Synonyms: DC, warehouse
- Additional metadata: dataOwner = Supply Chain

## 4. Product

- Description: An item sold in stores. StorageClass is FROZEN, PERISHABLE or AMBIENT. MaximumStorageTempC is the warmest safe storage temperature.
- Table: `merchandise.product`
- Key: ProductId
- Synonyms: item
- Additional metadata: dataOwner = Merchandising

| Property | Description |
|---|---|
| ProductId | Unique ID of the product. |
| ProductName | Display name, for example Vanilla Bean Ice Cream. |
| Brand | Brand printed on the product. |
| Category | Merchandise category, for example Frozen or Dairy. |
| Subcategory | Finer group inside the category, for example Ice Cream. |
| StorageClass | How it must be stored: FROZEN, PERISHABLE or AMBIENT. |
| MinimumStorageTempC | Coldest safe storage temperature in Celsius. Blank for ambient products. |
| MaximumStorageTempC | Warmest safe storage temperature in Celsius. Blank for ambient products. |
| ShelfLifeDays | Shelf life in days. Blank when it is not tracked. |
| SellByDateRequired | True when the product must carry a sell-by date. |
| SupplierId | ID of the supplier of this product. |
| StandardUnitPrice | Standard selling price per unit, in USD. |
| StandardUnitCost | Standard cost per unit, in USD. |

## 5. FrozenProduct

- Description: A product that must stay frozen, safe at or below MaximumStorageTempC (-18 C).
- Table: `merchandise.frozen_product_mlv`
- Key: ProductId
- Parent: Product
- Synonyms: frozen item, frozen food
- Additional metadata: dataOwner = Merchandising; storageRule = Keep at -18 C or colder

## 6. PerishableProduct

- Description: A chilled product with a short shelf life.
- Table: `merchandise.perishable_product_mlv`
- Key: ProductId
- Parent: Product
- Synonyms: fresh item

## 7. Supplier

- Description: A company that supplies products to Lakeshore Retail.
- Table: `merchandise.supplier`
- Key: SupplierId
- Synonyms: vendor
- Additional metadata: dataOwner = Procurement

| Property | Description |
|---|---|
| SupplierId | Unique ID of the supplier. |
| SupplierName | Company name of the supplier. |
| Country | Two-letter country code of the supplier. |
| ServiceLevelTargetPct | Agreed service level target, in percent. |
| PrimaryContactRole | Role to contact at the supplier. |
| Active | True when the supplier is active. |

## 8. RefrigerationUnit

- Description: A freezer unit operating in a store. MaximumSafeTempC is the warmest safe temperature for the unit.
- Table: `network.refrigeration_unit`
- Key: UnitId
- Namespace: coldchain
- Synonyms: freezer, fridge
- Additional metadata: dataOwner = Facilities

| Property | Description |
|---|---|
| UnitId | Unique ID of the freezer unit. |
| StoreId | ID of the store where the unit operates. |
| Model | Manufacturer model of the unit. |
| Zone | Frozen zone in the store, Frozen A or Frozen B. |
| MinimumSafeTempC | Coldest safe temperature for the unit, in Celsius. |
| MaximumSafeTempC | Warmest safe temperature for the unit, in Celsius. |
| CommissionedDate | Date the unit went into service. |
| Active | True when the unit is in service. |

## 9. RefrigerationTelemetry

- Description: One sensor reading from a refrigeration unit, every 5 minutes. TemperatureC is in Celsius.
- Table: `RefrigerationTelemetry (eventhouse)`
- Key: TelemetryId
- Namespace: coldchain
- Synonyms: sensor reading
- Additional metadata: readingInterval = 5 minutes

| Property | Description |
|---|---|
| TelemetryId | Unique ID of the sensor reading. |
| UnitId | ID of the refrigeration unit that sent the reading. |
| Timestamp | Time of the reading, in UTC. |
| TemperatureC | Measured temperature in Celsius. |
| HumidityPct | Relative humidity, in percent. |
| DoorOpen | True when the freezer door was open at the reading. |
| SensorStatus | Health of the sensor, for example OK. |

## 10. Inventory

- Description: The current inventory position of one product in one store.
- Table: `operations.inventory_position`
- Key: StoreId + ProductId
- Synonyms: stock position, inventory position
- Additional metadata: onShelfAvailabilityPct = Sum of ShelfAvailableUnits divided by sum of ShelfCapacityUnits; blank if capacity is zero

| Property | Description |
|---|---|
| StoreId | Store that holds the stock. Part of the key. |
| ProductId | Product being counted. Part of the key. |
| SnapshotDateTime | Time of the inventory count, in UTC. |
| OnHandQuantity | Units in the store now. |
| SafetyStockQuantity | Minimum units the store should keep. |
| ReorderPointQuantity | Stock level at which to reorder. |
| InboundQuantity | Units on the way to the store. |
| ShelfAvailableUnits | Units on the shelf, ready to sell. |
| ShelfCapacityUnits | Units the shelf can hold. |
| NextDeliveryDateTime | Next expected delivery, in UTC. |
| InventoryStatus | 1 = AT_RISK, on hand is below safety stock. 0 = HEALTHY. |

## 11. Shipment

- Description: A replenishment shipment from a distribution center to a store. Compare EstimatedArrival with ScheduledArrival to find delays.
- Table: `operations.shipment`
- Key: ShipmentId
- Synonyms: delivery, replenishment
- Additional metadata: dataOwner = Supply Chain

| Property | Description |
|---|---|
| ShipmentId | Unique ID of the shipment. |
| FromLocationId | Distribution center that sends the shipment. |
| ToStoreId | Store that receives the shipment. |
| ProductId | Product being shipped. |
| Quantity | Units in the shipment. |
| ScheduledArrival | Planned arrival time, in UTC. |
| EstimatedArrival | Latest expected arrival time, in UTC. |
| Status | PLANNED, IN_TRANSIT or DELIVERED. |
| Carrier | Transport company. |
| TemperatureControlled | True when the shipment travels in a cooled vehicle. |

## 12. Sale

- Description: One sales transaction line. Net sales is the sum of NetSalesAmount.
- Table: `operations.sale`
- Key: SaleId
- Synonyms: transaction
- Additional metadata: currency = USD

| Property | Description |
|---|---|
| SaleId | Unique ID of the sales line. |
| StoreId | Store where the sale happened. |
| ProductId | Product that was sold. |
| SaleTimestamp | Date and time of the sale. |
| Units | Units sold. |
| NetSalesAmount | Sales value after discount, in USD. |
| CostAmount | Cost of the units sold, in USD. |
| DiscountAmount | Discount already taken off NetSalesAmount, in USD. |
| Channel | STORE is an in-store sale, PICKUP is an order picked up. |

## Relationships

| Name | Origin | Target | Column in origin | Column in target | Description |
|---|---|---|---|---|---|
| installedAt | RefrigerationUnit | Store | StoreId | LocationId | The store where the refrigeration unit operates. |
| readingFrom | RefrigerationTelemetry | RefrigerationUnit | UnitId | UnitId | The unit that produced the sensor reading. |
| stockedAt | Inventory | Store | StoreId | LocationId | The store holding this inventory position. |
| positionFor | Inventory | Product | ProductId | ProductId | The product this inventory position counts. |
| deliversTo | Shipment | Store | ToStoreId | LocationId | The store receiving the shipment. |
| originatesAt | Shipment | DistributionCenter | FromLocationId | LocationId | The distribution center sending the shipment. |
| containsProduct | Shipment | Product | ProductId | ProductId | The product being replenished. |
| occursAt | Sale | Store | StoreId | LocationId | The store where the sale happened. |
| soldProduct | Sale | Product | ProductId | ProductId | The product sold. |
| suppliedBy | Product | Supplier | SupplierId | SupplierId | The supplier responsible for the product. |

Additional metadata on every relationship: cardinality = many to one
