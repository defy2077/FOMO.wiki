
Match Making microservice is made with help of Django and Python.

The following are APIs.
As of 31/08/2021 the data is generated randomly and tested accordingly.

All Info on drivers:
http://paraspravaig.pythonanywhere.com/Match/drivers 


All Info on Customers:
https://paraspravaig.pythonanywhere.com/Match/cust 


Drivers Near to any Location:
→ https://paraspravaig.pythonanywhere.com/Match/near/<pick_up_lat>/<pick_up_long>/<radius_in_km>

Ex: https://paraspravaig.pythonanywhere.com/Match/near/12.9256178092881000/77.7001653246014000/3
Calculated with the following Logic:
1 lat, long has a distance of 111 Kms.

i.e distance pick_up -> Drop = 
pow(((numpy_array["lat"]-temp_lat)*111) , 2) + pow(((numpy_array["long"]-temp_long)*111) , 2)
Drivers Nearby according to Road traffic and time:
→ https://paraspravaig.pythonanywhere.com/Match/near/<pick_up_lat>/<pick_up_long>/<radius_in_km>
Ex: https://paraspravaig.pythonanywhere.com/Match/time/12.9256178092881000/77.7001653246014000/3
You can choose the driver at the top with your own preferences.

Logic:
By using the API Above All drivers in a given radius are Derived. (This is done to minimize the time and iterations)
And a GCP Distance API is used to get live ETA and EDA.

https://maps.googleapis.com/maps/api/distancematrix/json?units=metric&origins={lat},{long}&destinations={des_req}&key=AIzaSyBMOa1oPdPra7TZE3XvcBLbiEqCagY_RM8".format(lat = lat , long = long, des_req = des_req)https://maps.googleapis.com/maps/api/distancematrix/json?units=metric&origins={lat},{long}&destinations={des_req}&key=AIzaSyBMOa1oPdPra7TZE3XvcBLbiEqCagY_RM8".format(lat = lat , long = long, des_req = des_req)

Then the data is sorted according to preferences. 
