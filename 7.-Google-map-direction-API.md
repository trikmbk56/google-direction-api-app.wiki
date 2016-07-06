* Trước hết cần khai báo 2 biến  
```
var directionsService = new google.maps.DirectionsService();
var directionsDisplay = new google.maps.DirectionsRenderer();
```
directionsService để sử dụng các hàm do google map direction API cung cấp để tìm đường đi giữa 2 điểm trên bản đồ  
directionsDisplay để hiện thị đường đi tìm được  
* Hàm định tuyến directionsService.route yêu cầu đầu vào là  
```
var request = {
  origin: "Mansoura, Daqahlia, Egypt", // điểm đầu
  destination: "Cairo, Egypt", // điểm đến
  travelMode: google.maps.DirectionsTravelMode.DRIVING // phương tiện đi lại: driving, walking, bicycling hoặc transit
};
// điểm đầu hoặc điểm đến có thể là new google.maps.LatLng(latValue, longValue) chứ ko nhất thiết phải là address
```
* Tìm và hiển thị đường đi giữa 2 điểm
```
directionsService.route(request, function(response, status) {
  if (status == google.maps.DirectionsStatus.OK) {
    directionsDisplay.setDirections(response); // hiển thị đường đi nếu tìm được
  }
  else alert(status);
});
```