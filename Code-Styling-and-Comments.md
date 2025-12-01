Code Styling and Comments



Our project follows a consistent 'CAMELCASE' naming convention across both the frontend (JavaScript) and backend (Node.js). 

This includes:
     - Variables: `imageUrl`, `userId`, `analysisData`
     - Functions: `analyzeImage()`, `uploadToStorage()`, `getUserHistory()`
     - File names and folders: `routes/upload.js`, `utils/logger.js`

For classes or constructors, we use 'PascalCase' (e.g., `StorageClient`, `VisionService`).


Commenting Approach:

This project is documented with clear, descriptive comments throughout the codebase. Here in the code, comments explain both what the code is doing and why it is needed.

Comment Types Used:

- Top-of-file comments
  Explain the purpose of each file (e.g., routes, services, utils)

- Function-level comments 
   Each function includes a summary of:
    - What it does  
    - Input parameters  
    - Return values  

- Inline comments 
   Used to explain important logic, such as:
    - Uploading to Cloud Storage  
    - Making Vision API calls  
    - Constructing Gemini prompts  
    - Handling Firestore interactions  

Example of Our Comment Style:



