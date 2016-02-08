Server deployment is meant to be done with a cluster aware or scalable application server such as Apache Tomcat 8 that can also share the user sessions (with the addition of another database module such as MySQL).

The file web.xml contains some default values but each instance in the cluster can override any of the values with a context.xml file.