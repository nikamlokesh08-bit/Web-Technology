npm iniy -y

npm i express 
npm i nodemailer
npm i mongoose 

npm i ejs



npm init -y

npm i express

use cdac2025;

db;
show collections;
db.creatCollection("user");
db.users.insert([
    {"name":"john","email":"john21@gmail.com","password":1234},

     {"name":"om","email":"om8787@gmail.com","password":987},

      {"name":"kaju","email":"kaju001@gmail.com","password":000},

       {"name":"chhiki","email":"chhiki21@gmail.com","password":9899},

        {"name":"don","email":"don2121@gmail.com","password":9999}
]);
db.users.find().pretty();
db.users.find({
    "name" : "mark"
}).pretty();


db.users.find({
    "password" : {$gt : 1234}
}).pretty();

db.users.update({
    "name" : "bark"
},{
    "name" : "max","password": 9987

});

db.users.remove({
    "name" : "max"
});


