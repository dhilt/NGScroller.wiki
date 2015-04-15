Welcome to the ui.scroll samples wiki!

### Entire window scrollable, infinite dataset

Here is the pure ui-scroll directive, without ui-scroll-viewport. The entire window is scrollable. 

`<div ui-scroll="item in datasource">*{{item}}*</div>`

Try [Entire window scrollable demo](http://rawgit.com/Hill30/NGScroller/master/src/examples/windowviewport.html).

Here the datasource is defined as service with infinite dataset emulation ([read more](Datasource-as-service)).

### Viewport directive, finite dataset

Here we have a ui-scroll-viewport directive which provides the space where the items from the dataset are to be shown.

	<ul ui-scroll-viewport class="viewport">
	  <li ui-scroll="item in datasource">{{$index}}: {{item}}</li>
	</ul>

Try [Persistent scroll demo](http://rawgit.com/Hill30/NGScroller/master/src/examples/persistentScroll.html).

Here the datasource is defined as service with finite dataset emulation ([read more](Datasource-as-service)).

### Coexistence of two scrollers with single datasource

Try [Multiple lists demo](http://rawgit.com/Hill30/NGScroller/master/src/examples/customviewport.html).

Here the datasource is defined as service with infinite dataset emulation ([read more](Datasource-as-service)).