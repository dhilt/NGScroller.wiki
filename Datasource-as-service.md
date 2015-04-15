CoffeeScript code of datasource service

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

JavaScript code of datasource service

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

_Note_ that the 100ms delay of $timeout is just for server response delay emulation! There must not be any $timeout in your code.