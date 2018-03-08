# Background
In case you need to return more than 1 value in a GlideAjax call you can do it with this solution.<br />
Solution found on ServiceNow community https://community.servicenow.com/thread/173118

# Solution
## Client Script
In this case we'll pass 2 parameters, the first contains the sys_id and the second the display name.<br />

`function onChange(control, oldValue, newValue, isLoading, isTemplate) {`
	`if (isLoading || newValue === '') {`
		`return;`
	`}`
	`//AJAX call to lookup Service Offering`
	`var ga = new GlideAjax('skaFinanceUtils');`
	`ga.addParam('sysparm_name','getServiceOffering');`
	`ga.addParam('sysparm_skaCategory', newValue);`
	`ga.getXML(parseSO);`
`}`

`function parseSO(response) {`
	`var answer = response.responseXML.documentElement.getAttribute("answer");`
	`if (answer){`
		`answer = answer.evalJSON();`
		`g_form.setValue('service_offering', answer.so_id, answer.so_name);`
	`}`
`}`

## Script Include

`var skaFinanceUtils = Class.create();`
`skaFinanceUtils.prototype = Object.extendsObject(global.AbstractAjaxProcessor, {`

	`getServiceOffering: function(){`
		`var cat = this.getParameter('sysparm_skaCategory');`
		
		`//Get the Service Offering for the Category`
		`var so = new GlideRecord('u_ska_category');`
		`so.get(cat);`
		
		`//Create an object with parameters`
		`var obj = {};`
		`obj.so_id = so.getValue('u_service_offering');`
		`obj.so_name = so.getDisplayValue('u_service_offering');`
		
		`//Create a json object with the parameters`
		`var json = new JSON();`
		`var data = json.encode(obj);//JSON formatted str
</javascript>ing`
		
		`return data;`
	`},`
	
    `type: 'skaFinanceUtils'`
`});`