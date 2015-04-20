Here the [datasource as service](#asService) and the [datasource on scope](#onScope) implementations are demonstrated. The _get_ method provides a request to server for _count_ items from _index_ position. The _result_ is unlimited, so we have an infinite data set. Also, here is the [finite dataset emulation](#finiteDataset) implementation in the end of the document.

Note that the _100ms_ delay of $timeout is just for server response delay emulation! There must not be any $timeout in your code.

<a name="asService"/>
### Datasource as service

##### CoffeeScript code of datasource service

	angular.module('application', ['ui.scroll', 'ui.scroll.jqlite'])
	  .factory( 'datasource', [
	    '$log', '$timeout'
	    (console, $timeout) ->

	      get = (index, count, success)->
	        $timeout ->
	          result = []
	          for i in [index..index + count-1]
	            result.push "item ##{i}"
	          success(result)
	        , 100

	      {get}
	  ])

##### JavaScript code of datasource service

	angular.module('application', ['ui.scroll', 'ui.scroll.jqlite'])
	  .factory('datasource', [
	    '$log', '$timeout', 
	    function(console, $timeout) {

	      var get = function(index, count, success) {
	        $timeout(function() {
	          var result = [];
	          for (var i = index; i <= index + count - 1; i++) {
	            result.push("item #" + i);
	          }
	          success(result);
	        }, 100);
	      };

	      return {
	        get: get
	      };
	    }
	]);

<a name="onScope"/>
### Datasource on scope

##### CoffeeScript code of datasource on scope

	angular.module('application', ['ui.scroll', 'ui.scroll.jqlite'])
	  .controller('mainController',
	    [ '$scope', '$timeout'
	      ($scope, $timeout)->

	        $scope.datasource = {}

	        $scope.datasource.get = (index, count, success)->
	          $timeout ->
	            result = []
	            for i in [index..index + count-1]
	              result.push "item ##{i}"
	            success(result)
	          , 100

	        $scope.datasource =  datasource
	    ])

##### JavaScript code of datasource on scope

	angular.module('application', ['ui.scroll', 'ui.scroll.jqlite'])
	  .controller('mainController',
	    '$scope', '$timeout', 
	    function($scope, $timeout) {

	      $scope.datasource = {};
	      $scope.datasource.get = function(index, count, success) {
	        $timeout(function() {
	          var result = [];
	          for (var i = index; i <= index + count - 1; i++) {
	            result.push("item #" + i);
	          }
	          success(result);
	        }, 100);
	      };
	    }
	]);

<a name="finiteDataset"/>
### Emulation of finite dataset example (CoffeeScript)

	min = -40
	max = 100

	get = (index, count, success) ->
	  $timeout ->
	    result = []
	    start = Math.max(min, index + offset)
	    end = Math.min(index + offset + count - 1, max)

	    if (start <= end)
	      for i in [start..end]
	        result.push "item #{i}"

	    success(result)
	  , 100