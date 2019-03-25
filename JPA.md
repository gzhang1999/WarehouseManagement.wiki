# JPA Mapping
## ManyToOne with uni-direction
When we only need to know the other part of the relation from one direction(for example, for inventory, we need to know the item and item footprint information, but for item / item footprint, we don't know to keep the reference back to inventory), we can defined an unidirection

Inventory.java
```java
    @ManyToOne(fetch = FetchType.EAGER)
    @JoinColumn(name="item_footprint_id")
    private ItemFootprint itemFootprint;
```

## OneToMany & ManyToOne with bi-direction
This is used when one entity contains another entity, so we need to keep references in both entities. For example, area contains locations

Area.java
```java
    // mappedBy is the field name in the other side
    // For example, field area in the Location.java
    @OneToMany(
            mappedBy = "area",
            cascade = CascadeType.ALL,
            orphanRemoval = true
    )
    private List<Location> locations = new ArrayList<>();
```


Location.java
```java
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "area_id")
    private Area area;
```