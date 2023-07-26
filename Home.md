Welcome to the Customer Support Ticketing wiki!

# Introduction
Version: 0.12

Customer Support Ticketing System built with B4X as backend

**Depends on following libraries:**
- ByteConverter
- Encryption
- JavaObject
- jNet
- jServer
- Json
- jSQL
- jStringutils
- Velocity

Purchase the full source code: \
Paypal:	https://paypal.me/aeric80/

# Features
- Server: jServer (For production, it is a compiled jar to run on Linux or Windows VPS)
- Backend: Powered by EndsMeet framework and Web API Template 2 which produces JSON format REST API. Business logic coded with B4X.
- Database: SQLite. MySQL and other DBMS may be added in the future. MiniORM as query builder.
- Template: AdminLTE3 powered by Velocity Template Engine.
- Security: Session and password hashing. SQL prepared statements to prevent SQL injection.
- Email: SMTP with jNet library for registration, reset and change password.
- Knowledge: B4X. Require some skills in web development such as HTML, CSS and JavaScript (Bootstrap4 and jQuery).
- SEO: Pretty URL routes

# What this project is not about
Not PHP, .NET, Python \
Not a low code/no code app generator \
No BANano, BVAD3, SithasoDaisy \
No Vue, Angular, ReactJS \
Not PWA \
No NPM, Composer or package.json \
No compiled JavaScript or CSS \
No virtual environment or docker \
Not working in shared hosting \
No cookie, localstorage and JWT used \
Web API is not suitable for B4A or B4i clients*

Note: *I decided to remove the complexity of JWT and only focus on server session (stateful). However, it is possible to support mobile clients (stateless) with some modification but this is out of the scope of this project.

# How to use
1. Download and unzip the project.
2. Open it with B4J IDE
3. Run the project in Debug or Release mode. You will see something like this in the Logs:
```
Support server (version = 0.12) is running on port 6000 (redirecting to port 6060)
Open the following URL from your web browser
https://127.0.0.1:6060/support
```
4. You can hover your mouse pointer to Sub Process_Globals and a link will pop up showing "Click to browse". Click to open the app on your web browser.
5. To connect to MySQL server, go to Objects folder and open "config.ini". Uncomment the section for MySQL configuration. Save the file.
6. In B4J project, comment the line '#AdditionalJar: sqlite-jdbc-3.41.2.1 and uncomment the line #AdditionalJar: mysql-connector-java-5.1.49. (Make sure you are using the correct version of connector)
9. Follow step #4 to #5 above.

**Preview**
<img src="https://github.com/pyhoon/customer-support-ticketing-b4x/raw/main/Preview/preview-01.png" title="Homepage" />
<img src="https://github.com/pyhoon/customer-support-ticketing-b4x/raw/main/Preview/preview-02.png" title="Category" />
<img src="https://github.com/pyhoon/customer-support-ticketing-b4x/raw/main/Preview/preview-03.png" title="Documentation" />

**YouTube**

[![Alt text](https://img.youtube.com/vi/B4VbuLgOdLk/0.jpg)](https://youtu.be/B4VbuLgOdLk)
[![Alt text](https://img.youtube.com/vi/2YQFK8-ohnQ/0.jpg)](https://youtu.be/2YQFK8-ohnQ)

Made with ❤ in B4X

Download and Develop with B4J for FREE: https://www.b4x.com/b4j.html