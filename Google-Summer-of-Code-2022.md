# Install and set-up the Re3gistry 2 software
https://github.com/ec-jrc/re3gistry/blob/master/documentation/administrator-manual.md

The Re3gistry 2 is a reusable open source solution for managing and sharing "reference codes".

This administrator manual will cover the following topics:

    Installing and configuring the software
    Installing and configuring "registry service front-end web application"

The requirements to run the software are listed below:

    Machine with 4GB of RAM
    Apache Httpd server (or another Http server)
    Java 1.8 – versions higher than 1.8 should not be used, and the code should be compiled and run using Java 1.81
    Apache Tomcat 8.5 or 9.02
    Apache Solr 8.x3
    PostgreSQL 9.6 (the system supports other relational databases but it has been tested only on the specified one - for the list of supported database, please check this link.)

The prerequisites to follow this manual are:

    to have an instance of Apache Tomcat installed and configured to run with Java 1.8
    to have an instance of Apache Solr installed and configured
    to have PostgreSQL database server installed and configured (or an alternative relational database server)
    to have a HTTPD server installed


# This developer manual 
is intended for programmers wishing to customize or extend the Re3gistry 2 software. Programmers wishing to extend or customize the Re3gistry 2 software are expected to know and understand Java as well as object oriented design principles. The understanding of HTML, JS and rest services is also required.
https://github.com/ec-jrc/re3gistry/blob/master/documentation/developer-manual.md
A summary of some of the technologies used to implement the software is presented below.

    Programming language: Java (1.8)
    Middle-ware: EclipseLink (tested with PostgreSQL)
    Authentication: Apache Shiro
    Front-end languages and components:
        HTML 5
        jQuery 3.x
        Bootstrap 4.x


