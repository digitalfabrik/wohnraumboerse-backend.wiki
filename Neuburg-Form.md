The `formData` field for the form for Neuburg should contain the following values:
<table class="tg">
  <tr>
    <th class="tg-us36">key</th>
    <th class="tg-us36">type</th>
    <th class="tg-us36">values</th>
    <th class="tg-us36">description</th>
    <th class="tg-us36">required</th>
  </tr>
  <tr>
    <td class="tg-us36">surname</td>
    <td class="tg-us36">string</td>
    <td class="tg-us36"></td>
    <td class="tg-us36">The landlord's surname</td>
    <td class="tg-us36">:heavy_check_mark:</td>
  </tr>
  <tr>
    <td class="tg-us36">firstName<br></td>
    <td class="tg-us36">string</td>
    <td class="tg-us36"></td>
    <td class="tg-us36">The landlord's firstName</td>
    <td class="tg-us36">:x:</td>
  </tr>
  <tr>
    <td class="tg-us36">street</td>
    <td class="tg-us36">string</td>
    <td class="tg-us36"></td>
    <td class="tg-us36">The landlord's street and house number</td>
    <td class="tg-us36">:x:</td>
  </tr>
  <tr>
    <td class="tg-us36">zip</td>
    <td class="tg-us36">number</td>
    <td class="tg-us36">min: 10000<br>max: 99999</td>
    <td class="tg-us36">The landlord's zip code</td>
    <td class="tg-us36">:x:</td>
  </tr>
  <tr>
    <td class="tg-us36">location</td>
    <td class="tg-us36">string</td>
    <td class="tg-us36"></td>
    <td class="tg-us36">The landlord's place of residence</td>
    <td class="tg-us36">:x:</td>
  </tr>
  <tr>
    <td class="tg-us36">phone</td>
    <td class="tg-us36">string</td>
    <td class="tg-us36"></td>
    <td class="tg-us36">The landlord's phone number</td>
    <td class="tg-us36">:x:</td>
  </tr>
  <tr>
    <td class="tg-us36">totalArea</td>
    <td class="tg-us36">number</td>
    <td class="tg-us36">min: 0</td>
    <td class="tg-us36">The total area of the rented property</td>
    <td class="tg-us36">:heavy_check_mark:</td>
  </tr>
  <tr>
    <td class="tg-us36">totalRooms</td>
    <td class="tg-us36">number</td>
    <td class="tg-us36">min: 1</td>
    <td class="tg-us36">The total number of rooms of the rented property</td>
    <td class="tg-us36">:heavy_check_mark:</td>
  </tr>
  <tr>
    <td class="tg-us36">ofRooms</td>
    <td class="tg-us36">string array</td>
    <td class="tg-us36">'kitchen', 'bath', 'wc', 'child1', 'child2',  'child3', <br>'bed', 'hallway', 'store', 'basement', 'balcony'</td>
    <td class="tg-us36">An array of the rooms the rented object consists of</td>
    <td class="tg-us36">:heavy_check_mark:</td>
  </tr>
  <tr>
    <td class="tg-us36">moveInDate</td>
    <td class="tg-us36">Date</td>
    <td class="tg-us36">format: `YYYY-MM-DD`</td>
    <td class="tg-us36">The date the rented object is ready for move-in</td>
    <td class="tg-us36">:heavy_check_mark:</td>
  </tr>
  <tr>
    <td class="tg-us36">baseRent</td>
    <td class="tg-us36">number</td>
    <td class="tg-us36">min: 0</td>
    <td class="tg-us36">The base rent of the rented object</td>
    <td class="tg-us36">:heavy_check_mark:</td>
  </tr>
  <tr>
    <td class="tg-us36">runningCosts</td>
    <td class="tg-us36">number</td>
    <td class="tg-us36">min: 0<br>default: 0</td>
    <td class="tg-us36">The running costs of the rented object</td>
    <td class="tg-us36">:x:</td>
  </tr>
  <tr>
    <td class="tg-us36">ofRunningServices</td>
    <td class="tg-us36">string array</td>
    <td class="tg-us36">'heating', 'water', 'garbage', 'chimney', 'other'</td>
    <td class="tg-us36">An array of the services covered with the running costs</td>
    <td class="tg-us36">:heavy_check_mark:, if runningCosts &gt; 0</td>
  </tr>
  <tr>
    <td class="tg-us36">hotWaterInHeatingCosts</td>
    <td class="tg-us36">boolean</td>
    <td class="tg-us36">default: false</td>
    <td class="tg-us36">True if hot water is contained in the heating costs</td>
    <td class="tg-us36">:x:</td>
  </tr>
  <tr>
    <td class="tg-us36">additionalCosts</td>
    <td class="tg-us36">number</td>
    <td class="tg-us36">min: 0<br>default: false</td>
    <td class="tg-us36">The additional costs for the rented object, if there are any</td>
    <td class="tg-us36">:x:</td>
  </tr>
  <tr>
    <td class="tg-us36">ofAdditionalServices</td>
    <td class="tg-us36">string array</td>
    <td class="tg-us36">'garage', 'other'</td>
    <td class="tg-us36">An array of the additional services covered with the additional costs</td>
    <td class="tg-us36">:heavy_check_mark:, if additionalCosts &gt; 0</td>
  </tr>
</table>

Example: 
```javascript
"formData": {
		"surname": "Mustermann",
		"firstName": "Max",
		"street": "Hauptstraße 13",
		"plz": 86633,
		"location": "Neuburg an der Donau",
		"totalArea": 105,
		"totalRooms": 4,
		"ofRooms": ["bath", "child1", "child2", "bed", "kitchen", "hallway"],
		"baseRent": 680.35,
		"runningCosts": 30.20,
		"ofRunningServices": ["heating"],
		"hotWaterInHeatingCosts": true,
		"additionalCosts": 0,
		"ofAdditionalServices": []
	}
```