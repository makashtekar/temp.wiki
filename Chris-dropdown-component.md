
# dataform.html

```

<form ng-init="formId='form_'+index; ricOptions[formId] = [];initFormRicOption(formId)" id="{{formId}}"
```
<img width="871" alt="Screen Shot 2022-06-29 at 5 53 31 PM" src="https://user-images.githubusercontent.com/3789320/176435384-2b2d61c5-ef20-46c9-a1ea-99e2fdcf9cfa.png">



```
<div class="mb-2"><input form="dataform{{index}}" type="text" class="form-control" id="ric1"
		name="ric" ng-model="formData[index].ric" ng-required="true" list="ricOptions{{formId}}"
		size="4" ng-change="listenRicChange(formId, formData[index].ric)"></div>

<datalist id="ricOptions{{formId}}">
	<option ng-repeat="ro in ricOptions[formId]">{{ ro.value }}</option>
</datalist>

```
<img width="970" alt="Screen Shot 2022-06-29 at 5 26 25 PM" src="https://user-images.githubusercontent.com/3789320/176430701-4e9f330e-8f19-4a46-9e3a-4c248f43aa2a.png">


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
<img width="865" alt="Screen Shot 2022-06-29 at 5 27 01 PM" src="https://user-images.githubusercontent.com/3789320/176430793-e784ee6c-80bd-4fa2-b5c9-5f737671df7d.png">

# dataService.js

```
this.ricLookup = function (term) {


	// ATTENTION : UNCOMMENT THES 2 LINES FOR CALLING URL, COMMENT LINES ARE SECOND line starts with `returns`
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
<img width="984" alt="Screen Shot 2022-06-29 at 5 27 18 PM" src="https://user-images.githubusercontent.com/3789320/176430860-630f892e-7068-477e-911c-0705117c6cd6.png">

