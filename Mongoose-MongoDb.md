<!-- @format -->

# Mongoose

Moongoose object modeling for node.js

Mongoose maps documents to objects

```js
const car = new Car({ make: "Ford", model: "Mustang", year: 209 });

car = {
  make: "Ford",
  model: "Mustang",
  year: 209,
  save() {
    //some logic
  },
  method() {
    //some logic
  },
}; // object created
```

# Mongoose Schemas

In mongoose to connect to database's tables we need to create Schemas.

A schema contains all fields and data types of a given object.
[car] is the name of the identity , and then properties, fields such make, model, year , metrics as the same time you define the data types for each field.

A schema is like a blue print of a database's object.

```js
const CarSchema = mongoose.Schema("car", {
  make: { type: String, required: true, index: true },
  model: String,
  year: Number,
  metrics: {
    miles: Number,
    fuel: Number,
  },
});
```

# Creating a Database'object throwa Model

To create a model we need to use mongoose.model() method.
To define a model we use the method .model and we pass the table parameters (name and schema) for the car. Then you can create a instance of Car.

```js
const Car = mongoose.model("Caar", CarSchema);
```

```js
const myCar = new Car({ make: "Ford", model: "Mustang", year: 2020 });

const janesCar = new Car({ make: "Honda", model: "Civic", year: 2010 });
```

Now we have two recors in the database.

Under the hood Moongoose uses the MongoDB driver

# Fetch Datbase's Data throw Model

```js
const theMustang = await Car.findOne({ model: "Mustang" });
theMustan.year = 2020; //  updating the year field
theMustang.save(); // saving in the database
```

# Static and Instance Methods

For Instance searching for a car by make , you can add a new static method called findByMake

```js
CarSchema.statics.findByMake = async function byMake(make) {
  return this.find({ make });
};

const allHondas = await Car.findByMake("Honda");
```

There is a static method that is defined on car, so you dont have to have a instance of car, it is directly apply in the class.

For Instance, I want to add a method honk to each car. We use CarSchema.statics

```js
CarSchema.methods.honk = function honk() {
  console.log(` ${this.make} honks`);
}; // now each instance of a car will have a method honk

const theMustang = await Car.findOne({ model: "Mustang" });
theMustang.honl(); // Ford honkls
```

# Run the Files

1 -Set up environment:

- Add the files from Node Templat and run npm install
  2- Install dependencies
- Install MongoDb.

```js

npm install mongoose

```

## To have in main.

Mongoose offer a global connection.
If we require a model, it will use the database main connection setup in your server or index file.
