# JPA Mapping
## Many to One with unidirection
When we only need to know the other part of the relation from one direction(for example, for inventory, we need to know the item and item footprint information, but for item / item footprint, we don't know to keep the reference back to inventory), we can defined an unidirection
```Inventory.java
    @ManyToOne(fetch = FetchType.EAGER)
    @JoinColumn(name="item_footprint_id")
    private ItemFootprint itemFootprint;
```