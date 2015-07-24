Welcome to the exercise wiki!

<div id="Content">
    <button id="Add">Add Text</button>
</div>

<link rel="stylesheet" type="text/css" href="http://www.jointjs.com/downloads/joint.min.css" />
<script type="text/javascript" src="http://www.jointjs.com/downloads/joint.min.css"></script>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.3.15/angular.min.js">
<script type='text/javascript'>
$(function () {
  $('#Content').on('click', function () {
    $('<p>KS Test</p>').appendTo('#Content');
  });
});


var graph = new joint.dia.Graph;

var paper = new joint.dia.Paper({
    el: $('#myholder'),
    width: 600,
    height: 200,
    model: graph,
    gridSize: 1
});

var rect = new joint.shapes.basic.Rect({
    position: { x: 100, y: 30 },
    size: { width: 100, height: 30 },
    attrs: { rect: { fill: 'blue' }, text: { text: 'my box', fill: 'white' } }
});

var rect2 = rect.clone();
rect2.translate(300);

var link = new joint.dia.Link({
    source: { id: rect.id },
    target: { id: rect2.id }
});

graph.addCells([rect, rect2, link]);

</script>
