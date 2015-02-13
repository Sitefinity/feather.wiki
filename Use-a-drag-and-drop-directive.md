**sfDragDrop** is a directive that adds Drag & Drop functionality to an element. It is defined in a module with the same name, sfDragDrop, in the following JavaScript file: _client-components/fields/drag-drop/sf-drag-drop.js_. You also need to reference the following JavaScript file: _client-components/selectors/common/sf-selectors.js_.

The following CSS classes are added to the element:
- _sf-Drag-start_: when dragging is in progress;
- _sf-Drag-over_: when dragging is in progress over the element;

Expected attributes:
- _sf-template-html_: the markup that is passed here will be included at the beginning of the host element;
- _sf-data-transfer-callback_: delegate that sfDragDrop will call when drop occurs. _dataTransferObject_ will be resolved as an argument when calling the delegate ([DataTransfer API](https://msdn.microsoft.com/en-us/library/ie/ms535861(v=vs.85).aspx));

## Sample

HTML:
```HTML
  <div sf-drag-drop sf-data-transfer-callback="dataTransferDropped(dataTransferObject)"></div>
```

JavaScript:
```JavaScript
   $scope.dataTransferDropped = function (dataTransferObject) {
      if (dataTransferObject.files && dataTransferObject.files[0]) {
         alert(dataTransferObject.files[0].name);
      }
   };
```