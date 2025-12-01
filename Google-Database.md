 Google Database

Part 1: Firestore Setup and Data Structure

VintageVision uses Google Firestore to store all user information and the results of each image analysis. Firestore is a NoSQL document
database, which fits our JSON-based data and scales automatically.

Collections Used-

1. User:
   Stores account information.  

   - uid 
   - email
   - createdAt

2. Analysis:
    Stores the results for every uploaded image, including both Vision and Gemini outputs.  

    - imageUrl — link to file in Cloud Storage  
    - labels — clothing-related labels from Vision  
    - objects — detected objects  
    - colors — dominant colors  
    - era — predicted style era  
    - geminiSummary — full fashion analysis text  
    - recommendations  
    - timestamp

This structure allows the app to quickly retrieve all analyses for a given user and display them in the dashboard.

Part 2: Adding, Updating, and Querying Data

Adding Data:

When a user uploads an image:
1. The image is stored in **Cloud Storage**  
2. Vision API analyzes labels/objects/colors  
3. Gemini generates the fashion analysis  
4. A new Firestore document is created in `analysis` with all results

-Updating Data
 If an analysis is re-run, the document is updated with new fields such as a refreshed Gemini summary or updated labels.

-Deleting Data
 Deleting an entry removes the Firestore document and optionally the corresponding Cloud Storage image.




Firestore collection list




A single document view showing the stored analysis data
