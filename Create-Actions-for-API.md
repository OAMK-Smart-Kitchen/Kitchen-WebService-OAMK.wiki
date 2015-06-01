# Web API 2 Structure

* **Controller** – responsible for deciding what to do with a request. Show a view? Redirect?
* **ViewModel** – Represents the information model for the View in GET, and a deserialization target in a POST
* **View** – Responsible for translating a ViewModel into instructions for generating HTML for the view engines
* **ModelBinder** – Responsible for supplying the input model to a controller action

Source: https://lostechies.com/jimmybogard/2012/04/10/asp-net-web-api-mvc-viewmodels-and-formatters/

# How to POST data to a custom Model?
When posting data that isn't a model, you have to create ViewModel.<br />
For example you want to add new Member then you POST to the default route.
```json
{"name":"User Name","DateOfBirth":"01-01-1990","Email":"user@example.org","Admin":"True","Kitchen":{"Name":"Finland Kitchen","TemperatureFridge":"3.55"}}
```
If you want to login to a Kitchen you can provide an **email** and **password**. You can't post to the default route.<br />
You have to create a ViewModel, add the two parameters in the class.<br />
Now you can post to the action and deserialize the JSON data from the object without errors.
```json
{"Email":"user@example.org","Password":"c11083b4b0a7743af748c85d343dfee9fbb8b2576c05f3a7f0d632b0926aadfc"}
```
## Why would we don't include this 2 parameters in the url?
-> When using a SSL (HTTPS) the URL is not encrypted. So everyone can see the hashed password and the SSL is just for fun…
