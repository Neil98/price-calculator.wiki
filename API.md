The API offers two endpoints:
![image](https://user-images.githubusercontent.com/23082074/204637083-51ee6b8b-2fd8-479e-84d6-21b0cfa17e1c.png)
_swagger is configured at https://localhost:7181/swagger/index.html_

The `/Price` route is called by the frontend to get a price calculation based on the client's input, while the `/PersistedData`, which is meant for back-office use only, gets all the requests the clients ever made. 

The controllers are not responsible for much. They simply invoke service method/s and return the correct API response based on the calls' return values.

The business logic is further documented in the [Architecture page](https://github.com/Neil98/price-calculator/wiki/Architecture).