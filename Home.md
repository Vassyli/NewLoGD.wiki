# General Information
NewLoGD is a headless web service trying to implement the features of Legend of the Green Dragon 0.9.7+jt ext GER 3 while offering easy extensibility like LoGD implements it since version 0.9.8.

To achieve these goals, it implements a modern, routing based Controller/Model scheme and renders the content in JSON which can then be fetched by a JS application to offer a flexible user experience. Furthermore, it could be used in combination with a native Android or iOS App, bringing Legend of the Green Dragon finally to smart devices.

NewLoGD makes extensive usage of the new features PHP 7 offers and uses composer to deliver frameworks and an autoloader to increase flexibility. For example, it uses the Doctrine 2 framework to manage the database background-agnostic - you can use MySQL, MariaDB, PostgreSQL, MSSQL - whatever Doctrine supports, NewLoGD supports it as well.