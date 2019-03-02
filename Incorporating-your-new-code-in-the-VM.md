When making sure the Twitter Authentication worked in the VM I found that the following process made it a lot easier to successfully test and host my changes there. You should test your changes in the VM too before merging them into master, I'm leaving my process here because it might help you out as you do so.

## Debugging Production version of app

You might want to do this to make sure there aren't any obvious problems with the compiling/build process before you test your code in the VM. The VM uses the production version of the app so you'll need to switch to that here. It is best to do this locally, since it's faster/easier to make any needed changes. The purpose of this stage is to see if there are build errors, not to test your changes/feature in the browser.

1. set the `ASPNETCORE_ENVIRONMENT` environment variable to `Production`
2. Close the terminal, then open a new one (ASPNETCORE_ENVIRONMENT won't reset its value otherwise)
3. uncomment `app.UseDeveloperExceptionPage();` in the `Startup.cs` file
4. comment` app.UseExceptionHandler("/Error");` in the `Startup.cs` file (uncommenting/commenting these lines will give you 5. full error when the prod build fails)
6. in sm-analytic/sm-analytic: run `dotnet build`, then run `dotnet run`
7. Watch for build errors
6. If there are no build errors, set ASPNETCORE_ENVIRONMENT=Development, and reverse steps 3 & 4

## Change to your branch in the VM

After logging in to the VM:

1. Navigate to the `sm-analytic` app from the home directory
2. Run `git branch` to show available branches. If yours isn't there run `git fetch origin`.
3. checkout from the current branch to your own, run `git pull origin your-branch`, then `git checkout your-branch`

## Making sure your changes work in the VM

The app in the VM is in production mode. This means that when the app is run it likely won't display informative errors (prod prevents this for security reasons) by default. For this reason whenever you want to debug it you need to switch the app into development mode.

Keep in mind you might(?) be able to skip this section and go straight to the next. I just use this because I find it easier for debugging atm.

1. In `sm-analytic/sm-analytic`: run `dotnet build`, then run `dotnet run`
2. View the app at `http://myvmlab.senecacollege.ca:6448/` and test what you've made
3a. If there's a problem but it's not showing in the browser's debugging tool, it will probably WON'T display in the app's build output in the vm's terminal. To view the error, repeat steps 3 and 4 in the previous section by changing `Startup.cs` directly in the VM. No need to change it back afterwards, just run `git reset --hard` when you're done.
3b. OR change the environment variable ASPNETCORE_ENVIRONMENT to Development as you debug (to see how to do so check the `Other` section in the bottom of this page)

## Making your published changes work in the VM

The app is run from the `sm-analytic.dll` file in `bin/release/netcoreapp2.2/publish`. Therefore it's a good idea to test this as well. To do so run:

```
dotnet build
dotnet publish -c release
cd bin/release/netcoreapp2.2/publish
dotnet sm-analytic.dll
```

## Restarting the process that runs the app

This process is handled by `systemctl`. After successfully building and viewing your changes you'll need to restart this process. From any folder in the terminal run:

```
sudo systemctl stop sm-analytic.service
sudo systemctl start sm-analytic.service
sudo systemctl status sm-analytic.service
```

Then open and test your changes in `http://myvmlab.senecacollege.ca:6448`.
You might get an error at this stage, if so you'll probably have to switch to sm-analytic.service's Development environment to view the actual error.

```
sudo vi /etc/systemd/system/sm-analytic.service
```

Here you'll want to change `Environment=ASPNETCORE_ENVIRONMENT=Production` to
`Environment=ASPNETCORE_ENVIRONMENT=Development`

systemctl doesn't use the same environment variables as the rest of the system. It's env variables need to be set in this file.

## Finale

At this point you'll know that your changes can be merged into master without breaking anything. Make a PR, merge it when ready, update the master branch in the vm, republish the code, then restart systemctl.

In sm-analytic/sm-analytic:

```
git checkout master
git pull origin master
dotnet build
dotnet publish -c release
sudo systemctl stop sm-analytic.service
sudo systemctl start sm-analytic.service
```
At this point `http://myvmlab.senecacollege.ca:6448` based off the `master` branch should work with your changes. If there are errors after testing you can use the above sections for debugging.

## Other

If the terminal complains about a lack of disk space just run the command again.

How to set/change permanent environment variables on our VM:

1. Run `vi ~/.profile`
2. Add the environment variable to the end of the file

If you set environment variables on the command line they will expire when you exit from the VM.
