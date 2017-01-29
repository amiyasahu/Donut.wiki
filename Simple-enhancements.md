### To be updated
```js
// close the dropdown when hover out 
$('.action-buttons .dropdown-menu').hover(function() {}, function() {
  	var $e = $(this);
  	if(!$e.hasClass('open')) {
        $e.trigger('click');
    }
});  
```