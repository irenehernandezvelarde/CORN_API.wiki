Tenemos las tres tablas en la base de datos Railway.
![image](https://user-images.githubusercontent.com/95918506/219412860-d63393fe-1bf4-4c05-8547-17aa42ffc925.png)
User que tiene el telefono como primary key, el nombre, el apellido, el mail, la contraseña y su token.
![image](https://user-images.githubusercontent.com/95918506/219413176-bc2935c0-9bf0-46cd-b560-51d73691e9bb.png)
Después tenemos transactions que tiene un id autoincrementable, un destino y origen sobre el usuario que pide y quien realiza la transaccion, la cantidad que se paga por la transaccion, el token que contendrá un QR único, accepted que es un booleano que nos dirá si se ha aceptado, TimeSetup que es un date que indica cuando se pidio la transacción y TimeAccepted que es un date que indica cuando se aceptó.
![image](https://user-images.githubusercontent.com/95918506/219414529-94329a12-851e-42c6-86e4-3efd01fcf504.png)
Finalmente la tabla Buisness que indica los comercios y solo tiene id.
![image](https://user-images.githubusercontent.com/95918506/219414710-1e123581-0f33-45d1-83c8-d081173ce36a.png)
