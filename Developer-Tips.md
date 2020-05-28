A random list of things developers should read to get tips on developing Constellation using NetBeans.

# Reduce iterative development time

To reduce the load time of Constellation when doing iterative development you can create a "bootstrap" module suite which has no modules in it. It will still need to include the dependent module suites but because it doesn't have any modules itself, NetBeans is quicker at starting it when you run it locally from the IDE.

1. In NetBeans go to File -> New Project -> Java and Ant -> NetBeans Modules -> NetBeans Platform Application
1. Give it a name, e.g "Constellation Bootstrap"
1. In File Explorer copy the `branding` folder from Constellation over to where you created your bootstrap and override the `branding` folder
1. Right click -> Properties -> Libraries -> Add Project
1. Find the location where you cloned Constellation and click on OK
1. Right click -> Properties -> Libraries -> Resolve and click on OK
1. Right click -> Clean and Build
1. Right click -> Run

You should notice that Constellation opens much much quicker!

