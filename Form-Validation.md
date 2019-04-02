# Client Validation
We are using [jQuery Validation Plugin](https://jqueryvalidation.org/) to do the client validation

Client Example:
```javascript
<form   id="xxxxForm" method="get" action="">
    <input id="yyyy" name="yyyy" minlength="2" type="text" required>
</form>

<script>
    $("#xxxxForm").validate();
</script>
```