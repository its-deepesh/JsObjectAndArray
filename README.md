# JavaScript Objects and Arrays
In Day-8 we covered JavaScript `objects` and `arrays`.


## What is an object?
An `object` is a collection of related information stored as **key-value** pairs.

```
const student = {
  name: "Rahul",
  age: 16,
  city: "Delhi",
  marks: 92
};
```

## Why use objects
- group related data in one place  
- readable code - the keys explain what each value is  
- reusable and easy to maintain  
- used everywhere: users, products, orders, employees

## Accessing properties
There are two ways to read a value out of an object:

- ### Dot Notation
  Dot notation is the everyday choice.

  ```
  student.name;  
  ```

- ### Bracket Notation
  Use brackets when the key is stored in a variable, or has a space or special character in it.

  ```
  student["age"];
  ```

## Add, update & delete

```
student.school = "ABC School";   // add
student.marks = 95;   // update
delete student.city;   // delete
```

## Methods and this
A **method** is a function stored inside an object. Inside it, `this` refers to the object itself, so it can reach its own data.

```
const student = {
  name: "Rahul",
  greet() {
    console.log("Hello " + this.name);
  }
};
student.greet();
```

## Looping through an object

```
for (const key in student) {
  console.log(key, student[key]);
}
```

Three helpers that turn an object into arrays you can work with:

| **method** | **gives you** |
|------------|---------------|
| `Object.keys(obj)` | an array of the keys |
| `Object.values(obj)` | an array of the values |
| `Object.entries(obj)` | an array of [key, value] pairs |

## Nested objects
An object can hold another object inside it. You reach in with more dots.

```
const student = {
  name: "Rahul",
  address: { city: "Delhi", pin: 110001 }
};
student.address.city;
```

## Arrays (and arrays of objects)
An `array` stores multiple values in order. An **array of objects** is the shape real apps use most, a list of products, users, or orders.

```
const products = [
  { id:1, name:"Laptop", price:65000, stock:true },
  { id:2, name:"Mouse", price:500, stock:true },
  { id:3, name:"Keyboard", price:1200, stock:false },
  { id:4, name:"Monitor", price:18000, stock:true }
];
```

### forEach()
Do something for every item.

```
products.forEach(p => console.log(p.name));
```

### map()
Build a **NEW** array.

```
const names = products.map(p => p.name);
```

### filter()
Keep the matching items.

```
const expensive = products.filter(p => p.price > 10000);
```

### find()
The first match only.

```
const laptop = products.find(p => p.name === "Laptop");
```
