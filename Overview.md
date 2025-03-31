# **Mongoose Seeder Wiki**  

## **📌 Overview of Mongoose Seeder**  
Mongoose Seeder is a powerful tool that simplifies the generation of MongoDB documents based on **Mongoose schemas**. It allows developers to create **test data**, **seed databases**, and **simulate real-world datasets** without manually crafting JSON objects.  

Whether you're writing unit tests, populating a demo database, or bootstrapping an application, Mongoose Seeder provides an efficient way to automate data generation with fine-grained control over fields, dependencies, and structure.  

---

## **❓ Why Use Mongoose Seeder?**  

### ✅ **Automate Test Data Generation**  
Instead of manually crafting test documents, Mongoose Seeder can generate them automatically based on your **Mongoose models**, ensuring consistency and ease of maintenance.  

### ✅ **Flexible Field Customization**  
- Ensure unique values (`ensureUnique`)  
- Set probability for field inclusion (`probability`)  
- Modify values dynamically (`modify`)  
- Generate random yet realistic data  

### ✅ **Supports Complex Relationships**  
- Link generated documents to each other (`dependsOn`)  
- Populate reference fields with real MongoDB ObjectIds  
- Create arrays with dynamic values (`arrayOptions`)  

### ✅ **Quickly Seed Databases**  
Populate your MongoDB with **realistic test data** for development, demos, or prototyping without manually creating JSON seed files.  

---

## **🚀 Quick Start (Minimal Example)**  

Here's a basic example of how to generate **40 users** with `fname`, `lname`, and `_id` using Mongoose Seeder.  

### **1️⃣ Define a Mongoose Schema**  
```typescript
import mongoose, { Schema, model } from "mongoose";

type UserType = {
  _id?: mongoose.Types.ObjectId;
  fname: string;
  lname: string;
};

const userSchema = new Schema<UserType>({
  fname: String,
  lname: String,
});

const User = model<UserType>("User", userSchema);
```

### **2️⃣ Generate and Save 40 Users Using Mongoose Seeder**  
```typescript
import { Seeder } from "mongoose-seeder";

const seeder = new Seeder(mongoUri); // Replace with your MongoDB URI
await seeder.init();

const users = seeder.generateModel({
  modelId: "users",
  mongooseModel: User,
  modelSettings: {
    repetitions: 40,
  },
});

console.log(users); 
/* Output:
[
  { _id: new ObjectId("..."), fname: "John", lname: "Doe" },
  { _id: new ObjectId("..."), fname: "Alice", lname: "Smith" },
  ...
]
*/

// Save generated users to MongoDB
await seeder.flush();
```

---

## **📥 Installation Guide**  
To get started with Mongoose Seeder, install it via npm or yarn:

```bash
npm install @yuvalhad1220/mongoose-seeder
```
or  
```bash
yarn add @yuvalhad1220/mongoose-seeder
```

You'll also need **Mongoose** if you haven’t installed it yet:  
```bash
npm install mongoose
```

For more details, visit the GitHub repository:  
👉 [Mongoose Seeder GitHub](https://github.com/YuvalHad1220/mongoose-seeder)
