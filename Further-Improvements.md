# Containerising the app
There is an open branch [feature/docker](https://github.com/Neil98/price-calculator/tree/feature/docker) with effort in this regard, but it is not yet fully functional. 

# Security
The `/PersistedData` endpoint can be secured such that requests from the Frontend cannot reach it, given that it is only meant for back-office use. [_Microsoft documentation on how to do this_](https://learn.microsoft.com/en-us/aspnet/core/security/cors?view=aspnetcore-7.0#enable-cors-with-endpoint-routing)


# Feature testing (SpecFlow)
These would add confidence in the system by ensuring that the different components of the system can work together, and that they give the expected results. They will also act as a more result-oriented documentation (rather than a technical one). **A similar project where this was achieved for a REST API can be seen [here](https://gitlab.com/neil_sciberras/booking-system/-/tree/master/testautomation).**

# UI
The UI is a bit neglected up till this point. It can surely be improved upon.