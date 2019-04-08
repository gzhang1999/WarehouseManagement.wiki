Some field may support Function Key(F1 ~ F12). The common function key is list
# F3
Generate a sequential number. For example, generate a fake LPN

# F5
Reload a auto complete or dropdown list controller's content

# Client Implementation
```html
<input type="text" class="form-control" id="XXXXX"
    data-fkey="F3" data-variable="lpn">
```
The server will use the 'variable' to find the right configuration and generate the next number(for F3 key)