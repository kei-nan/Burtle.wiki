## Welcome to the Burtle wiki!

**Installation:**
In a Burtle release you have two relevant files.
Burtle_x86.dll and Burtle_x64.dll.

Select the appropriate dll based on the version of Tortoise you are running.
Open the command line with administrator rights and run **regsvr32 burtle-dll-path**.

Open Tortoise >> Settings >> Issue Tracker Integration(Under Hook Scripts) and press Add.

You should see in the provider combo box an item with the name **BurtleProvider**.
Select it and select the working directory of the project you wish Burtle to operate from.
Press the options button and insert your Bugzilla login parameters.

In the next time you click commit you should see the Burtle button in the commit dialog.

**Possible issues:**
* If you can't see the BurtleProvider in the combo box then check that you registered the correct dll.
* If you can't see the Burtle button in the commit dialog then check the working path you specified in the Configure Issue Tracker Integration dialog.

I hope you will like this plugin.