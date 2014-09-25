Open the 3e IDE. Start a new project, or open an existing one.
On the start page, in the project tree, right click the Process node and select Add New Process Item to bring up the Add New Process dialog

Enter the name of your new process, for example WsMatter, but apply whatever naming convention you normally use.
The install type can be Test.
Press OK. The edit process window will open.

In the properties section on the right-hand side:
Set the Base Object ID to Matter.
Provide an appropriate description and process title, e.g. "Web service: Matter".

Right-click in the process diagram, and from the First Step sub-menu, select Save.
A tree with two branches will be shown.
Click on the FIRSTSTEP node.
In the properties window, change the value of the ID property from FIRSTSTEP to Save.

Right-Click the ellipses node that follows the SUCCESS node.
From the Next Step sub-menu, select END.
Right-Click the ellipses node that follows the FAILURE node.
From the Next Step sub-menu, select END.

Save the process, and close the window.

Build and publish your new process.
