# Remove Context Path 

When running your spring mvc, the context path is always `http://localhost:8080/myapp/`. In order to remove `myapp` we can do the following steps:

1. Go to Eclipse, Right click on your project > `Properties` > `Web Project Settings`. 

2. Rename your app to `/`. 

# Retain single name for project

It always occur that the issue happened with dispatcher servlet, when the project's name contains two verbs. Current single verb project name works fine. Still finding out what is the real issue that make dispatcher not working under that condition. 