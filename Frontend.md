The front-end side of this project, which is limited and needs more work, is built on top of the Visual Studio [ASP.NET Core with React.js](https://learn.microsoft.com/en-us/aspnet/core/client-side/spa/react?view=aspnetcore-7.0&tabs=visual-studio) template. Alongside that, additional online resources were used as guidelines, namely on how to [Submit Form Data To REST API In A React App](https://www.techomoro.com/submit-a-form-data-to-rest-api-in-a-react-app/).

The logic behind the below form can be found in [`App.js`](https://github.com/Neil98/price-calculator/blob/main/spa/ClientApp/src/App.js). On submit, the backend API to get prices is called on submit. An error message or the returned is then displayed based on the call's status.

### Initial view
<img src="https://user-images.githubusercontent.com/23082074/204633517-4db51b58-9a5c-4899-8486-86d0797768ed.png" width="300">

<br/>

### Happy path
<img src="https://user-images.githubusercontent.com/23082074/204633388-0307823a-b161-494a-aee3-a033fa9e9472.png" width="300">
<img src="https://user-images.githubusercontent.com/23082074/204633222-cba673af-03e9-4519-a8aa-22cc2be3bc69.png" width="300">

<br/>

### Erroneous scenario
<img src="https://user-images.githubusercontent.com/23082074/204633892-6be03fae-1785-4bae-9d17-e5a01d8fe70d.png" width="300">
<img src="https://user-images.githubusercontent.com/23082074/204634018-7ad51a38-10e4-43e0-8bf8-bba39357a32f.png" width="500">


