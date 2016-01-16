# Getting Started

## Install and Setup
- Install with bower: ``` bower install simple-table-directives ```
- add the main javascript file to your project: ``` bower_components/simple-table-directives/dist/simple-table-directives.js ```

## Use In Your Angular Project
Add ``` simple-table-directives ``` to your angular module.
```javascript
angular.module('myApp', ['simple-table-directives']);
```

### Use In Your View
Imagine you had an array of Store items in your application controller called ``` items ```.

```javascript
// In your ItemsController module.
// also works as expected with $scope
vm.items = Item.query();
```

Displaying a robust, sortable table is easy with the main sTable directive. ``` <s-table></s-table>```.
Simply pass in your list of models to your sTable with the ``` s-model-list ``` attribute.
```html
<s-table s-model-list="vm.items">
  <s-thead>
    <s-row>
      <s-column s-order-by="name">Name</s-column>
      <s-column s-order-by="description">Description</s-column>
    </s-row>
  </s-thead>
  <s-tbody>
    <s-row s-row-repeat>
      <s-cell>{{model.name}}</s-cell>
      <s-cell>{{model.description}}</s-cell>
    </s-row>
  </s-tbody>
</s-table>
```
