
# Incorrect column widths
## Problem
Both tables have the same column widths defined with column.width option. However table in “Tab 2” has column widths different from the table in “Tab 1”.


## Solution
Use the code below to recalculate column widths of all visible tables once a tab becomes active using columns.adjust() API method.
'''javascript
$('a[data-toggle="tab"]').on('shown.bs.tab', function(e){
   $($.fn.dataTable.tables(true)).DataTable()
      .columns.adjust();
});
'''