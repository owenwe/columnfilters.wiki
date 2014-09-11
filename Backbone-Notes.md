```javascript
var FilterWidgetType = Backbone.Model.extend({
	//if these are predefined from Backbone.Model then you're overriding them,
	//otherwise they act as instance properties/functions
	type:'no value set',
	testfunc:function(){ console.log('testfunc called on '+this.cid); },
	
	//if the options object contains 'parse' and 'collection' keys, they will be
	//processed with no need for an initialize override,
	//any other option property will need to be handled with an overridden initialize
	initialize:function(attributes,options){
		console.log(attributes);
		console.log(options);
	}
},
{
	//these can be static class properties or functions
	aStaticClassProperty:'foo'
});

var ifwt,ifwt2;

$(document).ready(function(e){
	ifwt = new FilterWidgetType();
	console.log(ifwt.type);//the class property
	console.log(ifwt.get('type'));
	console.log(FilterWidgetType.aStaticClassProperty);
	console.log(ifwt.constructor.aStaticClassProperty);
	FilterWidgetType.testfunc();
	
	var attr = {type:'bar', sniggles:'ploobie'}
	ifwt2 = new FilterWidgetType(attr);
	console.log(ifwt2.type);//the class property
	console.log(ifwt2.get('type'));
	console.log(ifwt2.constructor.aStaticClassProperty);
	FilterWidgetType.testfunc();
});
```
