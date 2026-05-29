```# 5-29-2026-Using-the-GeoJSON-API
import urllib.request
import urllib.parse
import json

service_url = "http://py4e-data.dr-chuck.net/opengeo?"

while True:
    address = input("Enter location: ")
    if len(address) < 1:
        break

    url = service_url + urllib.parse.urlencode({"q": address})
    print("Retrieving", url)

    data = urllib.request.urlopen(url).read().decode()
    print("Retrieved", len(data), "characters")

    js = json.loads(data)

    # Extract the first plus_code
    try:
        plus_code = js["features"][0]["properties"]["plus_code"]
        print("Plus code:", plus_code)
    except:
        print("No plus_code found")```
