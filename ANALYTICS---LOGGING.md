Analytics and Logging


Google Cloud Logging (Backend)

Our backend uses Winston + Google Cloud Logging to capture logs from the
deployed Cloud Run service. Each API call (Vision API, Gemini API, uploads)
is recorded for monitoring and debugging.

Below is an example of logs captured from the backend:

![WhatsApp Image 2025-12-01 at 11 28 00 AM (1)](https://github.com/user-attachments/assets/74a8e51b-95fe-4f24-bd2a-2696df5d385b)


Frontend Logging (Client-Side)
<img width="1819" height="802" alt="Screenshot 2025-12-02 065148" src="https://github.com/user-attachments/assets/8fa75e47-a916-4004-b759-7a08b64dec92" />
![WhatsApp Image 2025-12-01 at 11 28 00 AM](https://github.com/user-attachments/assets/340d5c18-00d6-44ae-a1a1-285f6ec2e871)



Our frontend uses Google Analytics (react-ga4) to track:

- Page views
- Button clicks
- Upload events
- Gemini API triggers

Example events tracked:
- "Uploaded Image"
- "Called Gemini API"
- "Visited Dashboard"

Below is an example Analytics dashboard screenshot:

![WhatsApp Image 2025-12-01 at 11 28 00 AM](https://github.com/user-attachments/assets/12b110f9-b2b6-48d6-ac2e-f14d6cc7d126)


 Google Analytics (Client + Server Tracking)

We implemented Google Analytics using both:

Client-side tracking (React / frontend)= Tracks page views, uploads, and user behavior.
Server-side tracking (Node.js / backend)= Tracks Gemini API calls, Vision API calls, and general API activity.


---

1.1 — Active Users: (Realtime Users)

<img width="1917" height="911" alt="image" src="https://github.com/user-attachments/assets/f6f4bdc1-8897-4ed6-9b34-22de6c4529e5" />


1.1.a — Visualization:
<img width="1819" height="802" alt="image" src="https://github.com/user-attachments/assets/633f78fe-9013-426b-a904-150194b6072c" />


1.1.b — Interpretation:
Active Users shows how many people were actively using the app. Spikes
occurred when friends and classmates tested the app, showing increased
engagement during sharing times.

1.1.c — Limitations:
Realtime is only active users — not total users. Ad-blockers may reduce accuracy.

---

1.2 — Session Duration

 1.2.a — Visualization
<img width="949" height="336" alt="image" src="https://github.com/user-attachments/assets/dda800d2-cc36-4c1d-846e-97b9af2ecfa6" />


1.2.b — Interpretation: 
 This shows how long users stayed. Longer sessions happened during image uploads and reading AI results.

 1.2.c — Limitations:
 Single-page apps sometimes track session duration inaccurately.

---

1.3 — Event Count (Uploads & AI calls)

1.3.a — Visualization
<img width="1917" height="911" alt="image" src="https://github.com/user-attachments/assets/8884b07c-90d8-48a5-aa9e-fd132cae6f42" />


1.3.b — Interpretation:
 This shows how many uploads, Gemini calls, and Vision calls were made.
Events increased during testing sessions.

1.3.c — Limitations:
 Duplicate events can occur due to reloads or API retries.


## 2.1 — Frontend Logging (React.js)

Below is an example of Google Analytics capturing realtime user activity from the frontend. This includes page views, event counts, and active
user tracking.

![WhatsApp Image 2025-12-01 at 11 28 00 AM](https://github.com/user-attachments/assets/82515574-9a45-4868-b0d4-8951eef0ac9d)


Analytics + Logging Full Report (PDF)

The complete Analytics & Logging report is included as a PDF:
[Analytics_and_Logging_Report_Complete.pdf](https://github.com/user-attachments/files/23885823/Analytics_and_Logging_Report_Complete.pdf)



