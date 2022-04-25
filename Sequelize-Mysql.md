<!-- @format -->

# SEquelize

It's a database abstaction layer.
It's ORM - Object relational mapper - it is similar to mongoose which is an object document mapper.

Allows you to connect to:

- MySQL
- SQLite
- PostgreSQL
  \_ ...

Her you can define a Car and then call sync() that will syncronize the model with the database. It create the static table in MySQL. It maps objects in NodeJs to entities in our database.

```js
const Car = sequelize.define("Car", { make: Sequelize.String });

sequelize
  .sync()
  .then(() => Car.create({ make: "Ford" }))
  .then((myCar) => {
    console.log(myCar.get({ plain: true }));
  });
```

# Transactions

Sequelize have transactions

```js
return sequelize.transaction((t) => {
  Car.create({ make: "Ford" }, { transaction: t }).then((myCar) => {
    myCar.setOwner(
      { firstName: "Daniel", lastName: "Khan" },
      { transaction: t }
    );
  });
});
```

## Install

```js
npm install sequelize mysql2
```
