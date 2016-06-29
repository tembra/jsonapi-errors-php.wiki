Overall we have some recommendations to you:
+ It is **strongly recommended** to create your own [Application Error Codes](https://github.com/tembra/jsonapi-errors-php/wiki/Application-Error-Codes) class;
+ When defining application error codes try to only define members that **will not** change from occurrence to occurrence of the problem (e.g. `title` and `detail`);
+ Members that **may** change from occurrence to occurrence of the problem can be defined when you raise the error through error function you call (e.g. `parameter` and `meta`).

If you misunderstand any concept of this package or simply wants to clarify a doubt do not hesitate to contact me on tdt@mytdt.com.br or post an issue.

Use this package with responsibility and have fun.

I hope I have saved you time :)

[← Documentation](https://github.com/tembra/jsonapi-errors-php/wiki/Documentation)