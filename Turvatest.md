# SQL Injection
Kui proovida SQL injectionit sooritada endpoindi kaudu, siis see ei õnnestu, tuleb error. Proovisime http://localhost:8080/question/1;DROP DATABASE tutkit;
http://localhost:8080/question/1 OR 1=1
Viimase puhul tuli ka, et ta ootab Longi mitte stringi.

# XSS Injection
![](https://www.upload.ee/image/9724538/Screenshot_2.png)
Kui veebilehelt proovida küsimust postidades teha XSS injectionit, siis v-html kuvab pärast küsimust vaadates selle tavalise tekstina ning ei käivita scripti. Kui proovida teha seda Postmanist, siis script on injectitud, aga seda ei käivitata peale DOM'i laadimist.
