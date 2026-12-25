# The six rules

On the Home tab, select Add, then Rule. Copy each part into the same box. After you type a key and a value, select the plus, so it is saved.

## 1. RecentMeansDataWindow

**Definition**

Recent means within the 24 hours before the latest reading or snapshot in the data, never relative to today's date.

**Linked ontology elements:** RefrigerationTelemetry.Timestamp, Inventory.SnapshotDateTime

**Description:** Use when a question says recent, lately or latest.

**Additional metadata:** ruleOwner = Data Team

## 2. ColdChainException

**Definition**

A refrigeration unit has a cold-chain exception when its TemperatureC stays above the stored frozen product's MaximumStorageTempC for more than 20 consecutive minutes.

**Linked ontology elements:** FrozenProduct.MaximumStorageTempC, RefrigerationTelemetry.TemperatureC

**Description:** Use for questions about freezer problems or frozen food at risk.

**Additional metadata:** ruleOwner = Facilities

## 3. BelowSafetyStock

**Definition**

An inventory position is below safety stock when OnHandQuantity is less than SafetyStockQuantity.

**Linked ontology elements:** Inventory.OnHandQuantity, Inventory.SafetyStockQuantity

**Description:** Use for questions about low stock or stock at risk.

**Additional metadata:** ruleOwner = Supply Chain

## 4. LowOnShelfAvailability

**Definition**

On-shelf availability % is the sum of ShelfAvailableUnits divided by the sum of ShelfCapacityUnits for the products in scope. The target is 95%; below 95% is low.

**Linked ontology elements:** Inventory.ShelfAvailableUnits, Inventory.ShelfCapacityUnits

**Description:** Use for questions about empty shelves or on-shelf availability.

**Additional metadata:** ruleOwner = Store Operations

## 5. LateReplenishment

**Definition**

A replenishment shipment is late when EstimatedArrival is more than four hours after ScheduledArrival.

**Linked ontology elements:** Shipment.ScheduledArrival, Shipment.EstimatedArrival

**Description:** Use for questions about late or delayed shipments.

**Additional metadata:** ruleOwner = Supply Chain

## 6. HighPriorityStore

**Definition**

A high-priority store is a store with PriorityTier = 'Tier 1'.

**Linked ontology elements:** Store.PriorityTier

**Description:** Use when a question asks about priority or important stores.

**Additional metadata:** ruleOwner = Store Operations
