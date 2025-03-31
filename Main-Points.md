# **Mongoose Seeder - Main Points**  

## **✅ What You Can Do with Mongoose Seeder**  

### 🔹 **Generate and Save Data to MongoDB**  
- Automatically create documents and persist them into your database.  
- Use `await seeder.flush()` to write generated data into MongoDB.  

### 🔹 **Use Helper Schemas for More Complex Data**  
- Generate Mongoose schemas dynamically.  
- Use generated data as input for seeding other models.  

### 🔹 **Create Various Data Types**  
- Supports **strings, numbers, booleans, and dates**.  
- Nested objects and arrays are possible using helper schemas.  

---

## **🚫 What Mongoose Seeder Doesn't Support (Yet)**  

### ❌ **Advanced Population (Referencing Other Models)**  
- Currently, there is no built-in way to automatically reference other documents, but it's on the roadmap.  

### ❌ **Schema Validation Before Insertion**  
- The library does not validate if the generated data conforms to your schema.  
- If the data structure is incorrect, MongoDB will throw an error on insertion.  

