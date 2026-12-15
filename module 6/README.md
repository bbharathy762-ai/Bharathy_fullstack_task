# Module 6 - MongoDB Employee Database

## 1. Database Details

- Database Name: Employee

- Collection Name: Employee

## 2. Employee Records

| ID | Name | Department |

|---|---|---|

| 1 | Arun | Full Stack Java |

| 2 | Priya | Data Analytics |

| 3 | Rahul | Java |

## 3. MongoDB Commands

### Display Databases

show dbs

### Select Database

use Employee

### Display Collections

show collections

### Insert Employee Records

db.Employee.insertMany(\[...])

### Display All Employees

db.Employee.find().pretty()

### Search Employee

db.Employee.findOne({id: 2})

### Update Employee

db.Employee.updateOne({id: 2}, {$set: {dept: "Data Analytics"}})

### Delete Employee

db.Employee.deleteOne({id: 3})

### Count Employees

db.Employee.countDocuments()

## 4. Result

MongoDB CRUD operations were practiced successfully using the Employee database.