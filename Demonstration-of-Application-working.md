# Demonstration of Application working

### User 1 — Vinapp Tester
![WhatsApp Image 2025-11-30 at 2 35 34 PM](https://github.com/user-attachments/assets/c5533e66-a61a-4f26-b047-59661dc5260d)
![WhatsApp Image 2025-11-30 at 2 35 55 PM](https://github.com/user-attachments/assets/1fb4fc78-5ac0-4f47-9991-dd94e4731638)
![WhatsApp Image 2025-11-30 at 2 36 10 PM](https://github.com/user-attachments/assets/03ec8beb-67c5-4768-a030-39009d340ea3)


### User 2 — Sravan
<img width="1871" height="856" alt="Screenshot 2025-11-30 150730" src="https://github.com/user-attachments/assets/3f2dcf38-b218-4431-8050-265af4c3d4c8" />
<img width="1879" height="818" alt="Screenshot 2025-11-30 150750" src="https://github.com/user-attachments/assets/84ac1f0b-bb59-4229-9df9-5b6f02a2c14a" />



 # Demonstration of the app before and after taking the images from social network 'X'

This is the app home screen before logging in or testing the app
<img width="1895" height="907" alt="Screenshot 2025-12-01 104926" src="https://github.com/user-attachments/assets/fb042706-a3a9-44b8-9fc2-11800368a38d" />


This is after logging in the app with your account and previously analyzed images
![WhatsApp Image 2025-11-30 at 2 35 34 PM](https://github.com/user-attachments/assets/b175d712-4e6e-4c70-bb24-fc647fa44ea1)


This is the image that you posted on your social media account 'X'
![WhatsApp Image 2025-12-01 at 11 03 57 AM](https://github.com/user-attachments/assets/d23007b8-535d-4afb-b6ca-38bb6dc6cbf9)



So upload this image in the app to get the fashion results
![WhatsApp Image 2025-12-01 at 11 03 45 AM](https://github.com/user-attachments/assets/94822028-d4d0-4e66-846e-2759e6c65853)


Here is the screenshot of the image upload for analyzing the results
<img width="1900" height="798" alt="Screenshot 2025-12-01 111923" src="https://github.com/user-attachments/assets/b241291d-7b01-4715-881a-8bdd6d0325ce" />


This is where the image is analyzed using Vision API and Gemini
<img width="1893" height="849" alt="Screenshot 2025-12-01 111938" src="https://github.com/user-attachments/assets/86c1d7a5-5706-42e5-94ad-8d1de3e1c97e" />


Here is the final result of the fashion analysis of the image given
<img width="1896" height="885" alt="Screenshot 2025-12-01 112001" src="https://github.com/user-attachments/assets/fa580c37-cb61-469c-8dab-cc489c0c03ec" />
<img width="1896" height="902" alt="Screenshot 2025-12-01 112023" src="https://github.com/user-attachments/assets/dd29e290-7bd2-4d77-b657-2200912a4f1f" />

Firestore collection screenshot



Firestore Document Screenshot




Here is the part where we used VISION API
<img width="1886" height="788" alt="Screenshot 2025-12-01 114552" src="https://github.com/user-attachments/assets/7407a0a4-e812-4ae8-bba6-55e1df24b6f6" />


Here is the part where we used GOOGLE GEMINI API usage


Below are the screenshots showing how the backend uses Google Gemini to analyze fashion elements. The Vision API results are processed and used to create a structured prompt for Gemini, which then returns detailed fashion analysis, style era identification, and recommendations.

Gemini API Code – Prompt, Model, and Parsing


Gemini Code (Part 1 – Preparing Labels & Objects)


<img width="1187" height="628" alt="Screenshot 2025-12-01 115545" src="https://github.com/user-attachments/assets/eb64385e-8300-4a9b-b9f8-d38ae15e4416" />


Gemini Code (Part 2 – Model Call & Prompt)


<img width="1192" height="603" alt="Screenshot 2025-12-01 115603" src="https://github.com/user-attachments/assets/cb670d2a-f23f-4b99-965a-21eb7420e8e0" />



Gemini Code (Part 3 – Parsing Response)


<img width="1121" height="437" alt="Screenshot 2025-12-01 115619" src="https://github.com/user-attachments/assets/37a8d7e2-d56b-400e-b62f-382ad4239f3c" />



How the App Uses Google Vision + Gemini AI

The analysis in our application happens in two steps:

1. Google Vision API:

Vision looks at the uploaded image and detects:
- Clothing items (coat, suit, shirt, pants, etc.)
- Objects (person, clothing)
- Colors
- Any text in the image

Vision basically tells the app *what is in the picture*.

2. Google Gemini AI:

After Vision finishes, the detected labels and objects are sent to
Google Gemini. Gemini uses this information to:
- Identify the fashion style/era
- Describe key clothing elements
- Analyze colors
- Give styling recommendations
- Produce a final written summary

Gemini tells the app what the fashion means.

Together, Vision provides the raw visual data, and Gemini provides the
final fashion interpretation and recommendations.

Below are the screenshots showing Vision’s extracted details and
Gemini’s generated fashion analysis.




Here is the vision API output




Here is the Gemini API Output
<img width="1896" height="885" alt="Screenshot 2025-12-01 112001" src="https://github.com/user-attachments/assets/2f83481e-1464-47d6-bab8-f33bc312910b" />



Here is the Gemini API Output
<img width="1896" height="902" alt="Screenshot 2025-12-01 112023" src="https://github.com/user-attachments/assets/52d7a13b-5a31-40fc-a7d0-5b1e8b0540eb" />










