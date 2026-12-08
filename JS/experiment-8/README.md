# Experiment 8: MongoDB CRUD Operations

## Aim
To perform Create, Read, Update and Delete (CRUD) operations on student records using MongoDB.

## Technologies Used
- MongoDB
- MongoDB Atlas
- MongoDB Shell (`mongosh`)

## Database Details
- Database: `studentDB`
- Collection: `students`

## 1. Select Database
```javascript
use studentDB
```

## 2. Insert Student Records (Create)
```javascript
db.students.insertMany([
    { rollNo: 1, name: "Rahul", age: 21, branch: "CSE" },
    { rollNo: 2, name: "Priya", age: 19, branch: "IT" },
    { rollNo: 3, name: "Aman", age: 22, branch: "CSE" },
    { rollNo: 4, name: "Neha", age: 20, branch: "ECE" },
    { rollNo: 5, name: "Arjun", age: 23, branch: "CSE" }
])
```

## 3. Display All Records (Read)
```javascript
db.students.find()
```

## 4. Find Students Older Than 20
```javascript
db.students.find({ age: { $gt: 20 } })
```

## 5. Update Student Age (Update)
```javascript
db.students.updateOne(
    { rollNo: 1 },
    { $set: { age: 22 } }
)
```

## 6. Delete Student Record (Delete)
```javascript
db.students.deleteOne({ rollNo: 2 })
```

## 7. Verify Records
```javascript
db.students.find()
```

## Important Concepts

| Operation | MongoDB Method |
|---|---|
| Create | `insertOne()` / `insertMany()` |
| Read | `find()` / `findOne()` |
| Update | `updateOne()` / `updateMany()` |
| Delete | `deleteOne()` / `deleteMany()` |

## Result
Successfully performed MongoDB CRUD operations including inserting, retrieving, updating and deleting student records.