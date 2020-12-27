Oblast pro zprávu předmětů

## createItem
```php
createItem(array $properties, string $type = 'general')
```
**properties**
* parametry předmětu

**type**
* typ předmětu

## viewItems
```php
viewItems(string $type = 'general')
**type**
* typ předmětu
```

## removeItem
```php
removeItem(int $id, string $DeletionDate, string $type = 'general', int $WarehouseID = null, string $DeletionNote = null)
```
**id**
* id odstraňovaného předmětu

**DeletionDate**
* Datum, kdy byl předmět vyřazen (nemusí být stejný, jako aktuální datum)

**type**
* typ předmětu

**WarehouseID**
* Id skladu, pokud se jedná o nemovitost, která je zároveň skladem

**DeletionNote**
* Poznámka