
# dataform.html

```
<div class="mb-2"><input form="dataform{{index}}" type="text" class="form-control" id="ric1"
		name="ric" ng-model="formData[index].ric" ng-required="true" list="ricOptions{{formId}}"
		size="4" ng-change="listenRicChange(formId, formData[index].ric)"></div>

<datalist id="ricOptions{{formId}}">
	<option ng-repeat="ro in ricOptions[formId]">{{ ro.value }}</option>
</datalist>

```


# dataform.js

```
$scope.ricOptions = [];


$scope.listenRicChange = function (formId, term) {
	$scope.initFormRicOption(formId, term);
}

$scope.initFormRicOption = function (formId, term = '') {
	let lookupResultPromise = dataservice.ricLookup(term);

	lookupResultPromise.then((lookRes) => {
		console.log('lookRes', lookRes)
		$scope.ricOptions[formId] = lookRes;

	});
}

```

# dataService.js

```
this.ricLookup = function (term) {


	// const url = `https://ibd-engineering.site.gs.com/global/api/ric_lookup`
	// return $http.post(url, { term, nyseNasdaqOnly: false, primaryOnly: true, includeDelisted: false, includeETFs: false, includeAdrGdrBdr: false })

	return new Promise((resolve, reject) => {
		const d = [{ "value": "DOCS.L", "label": "DR. Martens PLC (DOCS.L)", "currency": "GBP", "exchange": "LNSE", "country": "England", "rcic": "DOCS.L", "assetId": "MA1BG3ZV25MZNH77" }, { "value": "300612.SZ", "label": "Shunya International Marte-A (300612.SZ)", "currency": "CNO", "exchange": "SHZ", "country": "China", "rcic": "300612.SZ", "assetId": "MAYTVN8KX9S4PMK5" }, { "value": "MRTN.OQ", "label": "Marten Transport LTD (MRTN.OQ)", "currency": "USD", "exchange": "NASD", "country": "United States", "rcic": "MRTN.O", "assetId": "MA4B66MW5E27UAL9STD" }, { "value": "MARAS.HE", "label": "Martela Oyj (MARAS.HE)", "currency": "EUR", "exchange": "HELE", "country": "Finland", "rcic": "MARAS.HE", "assetId": "MA4B66MW5E27UAKVAFN" }, { "value": "MTLO.V", "label": "Martello Technologies Group (MTLO.V)", "currency": "CAD", "exchange": "CVE", "country": "Canada", "rcic": "MTLO.CCP", "assetId": "MABPNK47ZCVD84GD" }, { "value": "MMA.WA", "label": "Malkowski-Martech Sa (MMA.WA)", "currency": "PLN", "exchange": "WRSE", "country": "Poland", "rcic": "MMA.WA", "assetId": "MAEJCJ9W4BY0CFFM" }];;

		let re = new RegExp(term, 'ig')
		const filterd = d.filter((v) => re.test(v.value))
		resolve(filterd)
	});
}

```

