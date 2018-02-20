If you want to use this system for your institution, you will need to follow this documentation.

This system is developed using Java Enterprise Edition.

You need **not** to have a knowledge of JavaEE to implement this system in your institution. Here we have described the easiest way to do this so that anyone with system administration knowledge can do that. 

There are other better ways to implement which focus on improved performance and for that you need to have a good knowledge of Java EE.

Select a computer to run the system. It will be used as a server. The minimum server configuration include a core i-3 processor with a 8GB RAM.

Install a Operating system, preferably Ubuntu. If you already have another operating system, you can use that as well.
Download and install Netbeans IDE for JavaEE.

Clone the source code repository using Netbeans IDE. `https://github.com/buddhika75/la.git`

Create a blank database using a DBMS like MySQL. Using Netbeans, connect to the database to create a connection.

Configure the project to use the database.

Run the project and you will be able to access the web application in a URL like http://localhost:8080/la

Make an exception in the firewall for the selected post, default port if 8080.

If you want to access the application through internet also, get a static IP from the ISP and configure the port forwarding in the router.

