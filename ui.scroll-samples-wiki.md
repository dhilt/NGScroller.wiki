Welcome to the ui.scroll samples wiki!

* [Entire window scrollable, infinite dataset](#sample1) &#8658; [try](http://rawgit.com/Hill30/NGScroller/master/src/examples/windowviewport.html)
* [Viewport directive, infinite dataset](#sample2) &#8658; [try](http://rawgit.com/Hill30/NGScroller/master/src/examples/listScroller.html)
* [Coexistence of two scrollers with single datasource](#sample3) &#8658; [try](http://rawgit.com/Hill30/NGScroller/master/src/examples/customviewport.html)
* [Datasource on scope, not as service](#sample4) &#8658; [try](http://rawgit.com/Hill30/NGScroller/master/src/examples/scopeDatasource.html)
* [Preserves the scroll position on refresh, finite dataset](#sample5) &#8658; [try](http://rawgit.com/Hill30/NGScroller/master/src/examples/persistentScroll.html)
* [Cache over datasource](#sample6) &#8658; [try](http://rawgit.com/Hill30/NGScroller/master/src/examples/cache.html)

<br>

<a name="sample1"/>
### Entire window scrollable, infinite dataset

Here is the pure ui-scroll directive, without ui-scroll-viewport. The entire window is scrollable. 

	<div ui-scroll="item in datasource">*{{item}}*</div>

Also, there may be some additional attributes on ui-scroll directive, like this

	<div ui-scroll="item in datasource" top-visible="topItem" is-loading="loading">*{{item}}*</div>

Try [Entire window scrollable demo](http://rawgit.com/Hill30/NGScroller/master/src/examples/windowviewport.html).

Here the datasource is defined as service with infinite dataset emulation ([read more](Datasource)).

<br>

<a name="sample2"/>
### Viewport directive, infinite dataset

Here we have a ui-scroll-viewport directive which provides the space where the items from the dataset are to be shown. 

You may output your data as a list (try [li based scrollable lists demo](http://rawgit.com/Hill30/NGScroller/master/src/examples/listScroller.html))

	<ul ui-scroll-viewport class="viewport">
	  <li ui-scroll="item in datasource">{{$index}}: {{item}}</li>
	</ul>

or you may output your data as a table (try [td based scrollable lists demo](http://rawgit.com/Hill30/NGScroller/master/src/examples/tableScroller.html))

    <table ui-scroll-viewport class="viewport">
      <tr ui-scroll="item in datasource">
        <td class="index">{{$index}}</td>
        <td class="item">{{item}}</td>
      </tr>
    </table>

Here the datasources are defined as services with infinite dataset emulation ([read more](Datasource)).

<br>

<a name="sample3"/>
### Coexistence of two scrollers with single datasource

There may be two or more scrollers on single view wich are using the same datasource and wich are representing the same data in different ways.

Try [Multiple lists demo](http://rawgit.com/Hill30/NGScroller/master/src/examples/customviewport.html).

<br>

<a name="sample4"/>
### Datasource on scope, not as service

As it follows from documentation, the directive will first look for a property with the given name (_datasource_) on its $scope.

	<li ui-scroll="item in datasource">{{$index}}: {{item}}</li>

So you need to declare this object on scope of your controller and define method _get_ on it:

	$scope.datasource = {}
	$scope.datasource.get = function...

Try [Scope datasource demo](http://rawgit.com/Hill30/NGScroller/master/src/examples/scopeDatasource.html).

For more details about datasource on scope, follow [this page](Datasource).

<br>

<a name="sample5"/>
### Preserves the scroll position on refresh, finite dataset

There may be some ways to provide a persistance of scroller position, here we suggest the one of them, which requires two things...

First, you need to pass _top-visible-scope_ attribute in your view:

	<ul ui-scroll-viewport class="viewport">
	  <li ui-scroll="item in datasource" top-visible-scope="topVisible">{{$index}}: {{item}}</li>
	</ul>

Second, you need to introduce an _offset_ and _topVisible_ subscription in your logic layer:

	offset = parseInt($location.search().offset || '0');

	$rootScope.$watch((function() {
	  return $rootScope.topVisible;
	}), function() {
	  if ($rootScope.topVisible) {
	    $location.search('offset', $rootScope.topVisible.$index + offset);
	    return $location.replace();
	  }
	});

Try [Persistent scroll demo](http://rawgit.com/Hill30/NGScroller/master/src/examples/persistentScroll.html).

Here the datasource is defined as service with finite dataset emulation ([read more](Datasource)).

<br>

<a name="sample6"/>
### Cache over datasource

Due to some reasons it may be necessary to accelerate ui.scroll via server responses caching. Here we suggest one of the possible solutions. The additional complex object is to be declared on datasource:

	datasource.cache = { ... }

The main feature of this implementation is that the Facade pattern is used, and you don't need to worry about your original datasource, just initialize the cache:

	datasource.cache.initialize()

Try [Cache over datasource](http://rawgit.com/Hill30/NGScroller/master/src/examples/cache.html) and please follow the source code, because it too big to put it here.

<br>