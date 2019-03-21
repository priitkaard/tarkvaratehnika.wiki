# SQL Injection
Kui proovida SQL injectionit sooritada endpoindi kaudu, siis see ei õnnestu, tuleb error. Proovisime http://localhost:8080/question/1;DROP DATABASE tutkit;
http://localhost:8080/question/1 OR 1=1
Viimase puhul tuli ka, et ta ootab Longi mitte stringi.

# XSS Injection
Kui veebilehelt proovida küsimust postidades teha XSS injectionit, siis v-html kuvab pärast küsimust vaadates selle tavalise tekstina ning ei käivita scripti.