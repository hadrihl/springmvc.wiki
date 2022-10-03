Welcome to the springmvc wiki!

# Step-by-step cheatguide to setup Spring MVC Project

### Setup Apache Tomcat on Eclipse

Download Apache Tomcat 9/10 [Download](https://tomcat.apache.org/download-10.cgi). 

Go to `Window` > `Preferences` > `Server` > `Runtime Environment`. Click `Add`, then choose your Apache version. Click `Next`. Make sure that Tomcat installation directory is correct. Then click `Finish`. Click `Apply and Close`. So now your Apache Tomcat is ready. 

### Create a new Dynamic Web Project

Create a new Dynamic Web Project (`File` > `New` > `Dynamic Web Project`). Name your project accordingly. Choose Apache Tomcat (the one that you setup just now) as your `Target runtime`. Click Next. Click next (skip source folders on build path). Tick on "Generate web.xml" deployment descriptor". Then click `Finish`. 

### Convert Project to Maven Project

Right click on the project > Configure > Convert to Maven Project

### Configure Build Path

Right click on the project, Choose `Build Path` > `Configure Build Path`. Add Apache Tomcat in classpath. 

### Configure `web.xml`

Add this line inside. Name your servlet according to your project name: 

```xml
<servlet>

  	<servlet-name>mvc</servlet-name>

  	<servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>

  	<load-on-startup>1</load-on-startup>

  </servlet>

  <servlet-mapping>

  	<servlet-name>mvc</servlet-name>

  	<url-pattern>/</url-pattern>

  </servlet-mapping>
```

### Configure servlet dispatcher

Create a new file named `mvc-servlet.xml` in `WEB-INF` directory. Add this lines:

```xml
<?xml version="1.0" encoding="UTF-8"?>

 

<beans xmlns="http://www.springframework.org/schema/beans"

	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"

	xmlns:mvc="http://www.springframework.org/schema/mvc"

	xmlns:context="http://www.springframework.org/schema/context"

	xsi:schemaLocation="http://www.springframework.org/schema/beans

http://www.springframework.org/schema/beans/spring-beans-2.5.xsd

http://www.springframework.org/schema/mvc

http://www.springframework.org/schema/mvc/spring-mvc-3.1.xsd

http://www.springframework.org/schema/context

http://www.springframework.org/schema/context/spring-context.xsd">

 

<mvc:annotation-driven />

<context:component-scan base-package="mvc"/>

 

	<bean id="viewResolver"

		class="org.springframework.web.servlet.view.InternalResourceViewResolver">

		<property name="prefix">

			<value>/WEB-INF/views/</value>

		</property>

		<property name="suffix">

			<value>.jsp</value>

		</property>

	</bean>
</beans>
```

### Create a views directory to serve pages

Create a folder named `views` in `WEB-INF` directory. 

### Create a hello world jsp page

```html
<!doctype html>
<html>
    <head></head>
    <body>
        <h1>hello, world!</h1>
    </body>
</html>
```

### Update Dependencies on `pom.xml`

Below are common dependencies. Add these lines: 

```xml
<build>
    <plugins>
        <plugin>
          <artifactId>maven-clean-plugin</artifactId>
          <version>3.1.0</version>
        </plugin>
        <!-- see http://maven.apache.org/ref/current/maven-core/default-bindings.html#Plugin_bindings_for_war_packaging -->
        <plugin>
          <artifactId>maven-resources-plugin</artifactId>
          <version>3.0.2</version>
        </plugin>
        <plugin>
          <artifactId>maven-compiler-plugin</artifactId>
          <version>3.8.0</version>
        </plugin>
        <plugin>
          <artifactId>maven-surefire-plugin</artifactId>
          <version>2.22.1</version>
        </plugin>
        <plugin>
          <artifactId>maven-war-plugin</artifactId>
          <version>3.2.2</version>
        </plugin>
        <plugin>
          <artifactId>maven-install-plugin</artifactId>
          <version>2.5.2</version>
        </plugin>
        <plugin>
          <artifactId>maven-deploy-plugin</artifactId>
          <version>2.8.2</version>
        </plugin>
      </plugins>
  </build>
  
  <properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <maven.compiler.source>1.7</maven.compiler.source>
    <maven.compiler.target>1.7</maven.compiler.target>
  </properties>
  
  <dependencies>
     <!-- https://mvnrepository.com/artifact/javax.servlet/javax.servlet-api -->
<dependency>
    <groupId>javax.servlet</groupId>
    <artifactId>javax.servlet-api</artifactId>
    <version>4.0.1</version>
    <scope>provided</scope>
</dependency>
  
  <!-- https://mvnrepository.com/artifact/org.springframework/spring-webmvc -->
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-webmvc</artifactId>
    <version>5.3.23</version>
</dependency>
  </dependencies>
```

### Create a controller to serve page

Create a new class file named `HomeController.java` in `Java Resources` > `src/main/java`. Write a simple get page method. 

### Configure Maven Project

Right click on the project, choose `Run as` > `7 Maven Install`. Make sure that the build is success. 

### Run the project

Right clic on the project, choose `Run as` > `1 Run on Server`. Pick "Choose an existing server", and then choose your existing Apache Tomcat that you had setup. Click next. Make sure your project was configured. Then click `Finish`. 