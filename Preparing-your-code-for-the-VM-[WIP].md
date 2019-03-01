This doc is in progress, just need to iron our a few things.

When making sure the Twitter Authentication worked in the VM I found that the following process made it a lot easier to successfully test and host my changes there. You'll want to follow this process before merging your new branch to master.

## Debugging Production version of app

You'll want to do this to make sure there aren't any obvious problems with the compiling/build process before you test your code in the VM. The VM uses the production version of the app so you'll need to switch to that here. It is best to do this locally, since it's faster/easier to make any needed changes.

1. set the `ASPNETCORE_ENVIRONMENT` environment variable to `Production`
2. Close the terminal, then open a new one (ASPNETCORE_ENVIRONMENT won't reset its value otherwise)
3. uncomment `app.UseDeveloperExceptionPage();` in the `Startup.cs` file
4. comment` app.UseExceptionHandler("/Error");` in te `Startup.cs` file (uncommenting/commenting these lines will give you 5. full error when the prod build fails)
6. in sm-analytic/sm-analytic: run `dotnet build`, then run `dotnet run`
7. Watch for build errors
6. If there are no build errors, set ASPNETCORE_ENVIRONMENT=Development, and reverse steps 3 & 4

## Making sure your changes work in the VM

1. Navigate to the `sm-analytic` app from the home directory
2. Run `git branch` to show available branches. If yours isn't there run `git fetch origin`.
3. checkout from the current branch to your own, run `git pull origin`, then `git checkout your-branch`
4. In `sm-analytic/sm-analytic`: run `dotnet build`, then run `dotnet run`
5. View the app at `http://myvmlab.senecacollege.ca:6448/` and test when you've made
5. If there's a problem but it's not showing in the browser's debugging tool, it will probably WON'T display in the app's build output in the vm's terminal. To view the error, repeat steps 3 and 4 in the previous section by changing `Startup.cs` directly in the VM. No need to change it back afterwards, just run `git reset --hard` when you're done.

## Restarting the process that runs the app

This process is handled by `systemctl`. After successfully building and viewing your changes you'll need to restart this process. From any folder in the terminal run:

```
sudo systemctl start sm-analytic.service
sudo systemctl status sm-analytic.service
```

```
sudo systemctl stop sm-analytic.service
sudo vi /etc/systemd/system/sm-analytic.service
```

## Finale

At this point you'll know that your changes can be merged into master without breaking anything. Make a PR, merge it when ready, then:

1. Navigate to the `sm-analytic` app from the home directory
2. Checkout to the master branch and run `git pull origin`
3. 

At this point `http://myvmlab.senecacollege.ca:6448` at the `master` branch should work with your changes.

