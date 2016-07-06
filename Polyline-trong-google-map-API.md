* **Polyline** là đường nối giữa các điểm trên bản đồ  
* Code:  
```
var lineCoordinates = [
  new google.maps.LatLng(35.6894875, 139.6917064),
  new google.maps.LatLng(35.6072668, 140.1062907),
]; // lineCoordinates để lưu tập hợp các điểm sẽ được nối lại, có theo thứ tự, sẽ dùng làm polyline path

var lineSymbol = {
  path: lineCoordinates,
  scale: 4,
  strokeOpacity: 1,
  strokeColor: '#393'
}; // đây là polyline options

var linePath = createPolyline(map, lineSymbol);
function createPolyline(map,lineSymbol){
  linePath = new google.maps.Polyline(lineSymbol);
  linePath.setMap(map);
  return linePath;
}
```