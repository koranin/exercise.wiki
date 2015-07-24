Welcome to the exercise wiki!

<div id="Content">
    <button id="Add">Add Text</button>
</div>

<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.15/angular.min.js">
<script type='text/javascript'>
$(function () {
  $('#Content').on('click', function () {
    $('<p>Text</p>').appendTo('#Content');
  });
});
</script>
