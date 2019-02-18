This document describes how the front and backend share data currently. Below is a sedimentary diagram that shows how it works. The arrows show the direction of data on a component level (e.g. bar chart).

![](https://i.imgur.com/6SKStF0.png)

Calls to the .NET API can be made by either the controller or service, but as a best practice all of them are deferred to a special API service or our `services/api.service.js` file. This will make it easier and cleaner to write requests to the API. When you write a controller that gets data from the api, all you need to do is something like the following now:

```
getUserName() {
    this.apiService.get('GetUser')
      .subscribe(
        user => { 
            this.name = user.name;
        },
        error => { 
           console.log(error)
        }
      );
  }
```

Since API interaction is deferred to the service, it handles the nitty gritty of that process and makes API interaction a lot easier for the controllers.