# How to setup Dynamic URL to trigger change of data and function

- Step 1: Get the current URL (with the required parameters)
- Step 2: new Object with URL function and searchParams Method
- Step 3: use the new Object to access the parameters
- A small example of the process below.

```
        // Sample URL example
        // http://127.0.0.1:5500/state.html?state=up&year=2017
        var currentUrl = window.location.href;
        var url = currentUrl;
        var params = (new URL(url)).searchParams;
        var chosenState = params.get('state'), chosenYear = params.get('year');
```