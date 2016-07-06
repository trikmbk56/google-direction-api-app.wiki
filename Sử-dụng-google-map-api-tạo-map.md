### View:  
HTML:  
```
<h1>Map</h1>
<div id="map-container">
  <div id="map-canvas"></div>
</div>
```
CSS:  
```
#map-container {
  height: 800px;
  border-radius: 16px 16px;
  border-color: #fff;
  border-style: solid;
  box-shadow: 2px 2px 10px #B1B1B1;
  margin-top: 25px;
  border-width: 7px;
}

#map-canvas {
  height: 784px;
  width: 100%;
}
```

### JS in app/assets/javascripts/***.js
```
$(window).load(function() {
  loadScript();
});

function loadScript() {
  var script = document.createElement('script');
  script.type = 'text/javascript';
  script.src = 'https://maps.google.com/maps/api/js?v=3.23&key=' + 
    [API key] + 
    '&callback=initMap'
  document.body.appendChild(script);
}

var map;
function initMap() {
  map = new google.maps.Map(document.getElementById('map-canvas'), {
    center: {lat: 35.6894875, lng: 139.6917064},
    zoom: 10
  });
}
```

### Phân tích code:
* HTML + CSS: Không có gì  
* JS:  
Hàm loadScript để load google map API  
Hàm initMap để tạo google map và hiển thị trong thẻ div có id="map-canvas"  
Các thông số center, zoom là các map options  
{lat: 35.6894875, lng: 139.6917064} là tọa độ Tokyo trên google map