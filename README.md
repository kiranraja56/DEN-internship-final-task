Social Learning App

A Social Learning Android App built with Java + XML using Firebase and AdMob, combining quizzes, task management, group chat, and profile features into one cohesive application.

🚀 Features
🔑 Authentication & Onboarding
Firebase Authentication (Sign up / Login with Email & Password).
User profiles stored in Firebase Realtime Database (name, email,password).

Onboarding flow (3 screens):
Welcome screen
Features overview
Privacy & Terms (with “Finish” button).
Banner Ads on onboarding screens.
Interstitial Ad shown after onboarding before entering main app.

📝 Quiz Module
5 Multiple Choice Questions (MCQs).
10-second timer per question (auto-skip when time ends).
Score calculation and final results screen.
User scores saved in Firebase under their profile.

Quiz history available in the Profile tab.
✅ Task Manager Module
Add, edit, and delete tasks with title, description, priority, and status.
Filters: All / Pending / Done.
Tasks stored in Firebase Realtime Database (per user).
Real-time sync across multiple devices.

💬 Chat Module
Group chat with real-time messages using Firebase.
Users can send text messages.

🏠 App Navigation
Bottom Navigation with 4 sections:
Quiz
Tasks
Chat
Profile (quiz history, tasks count, user info)


📸 Screenshots
![WhatsApp Image 2025-08-25 at 21 24 10_149e547c](https://github.com/user-attachments/assets/99cc9182-de7d-4765-a37a-380f812812b2)
![WhatsApp Image 2025-08-25 at 21 24 29_bb208122](https://github.com/user-attachments/assets/fe7d1eaf-21a1-4c77-9b44-257a4a4ae33b)
│![WhatsApp Image 2025-08-25 at 21 24 13_a80ed2f9](https://github.com/user-attachments/assets/c395bbd6-9784-44b6-9986-8574803d5a5d)!
[WhatsApp Image 2025-08-25 at 21 24 27_12c71ec3](https://github.com/user-attachments/assets/4e792529-fb72-4eac-99b2-e77df568e6dc)
![WhatsApp Image 2025-08-25 at 21 24 12_c0991636](https://github.com/user-attachments/assets/c96773db-1cec-47a7-b65e-7c1d31458127)
![WhatsApp Image 2025-08-25 at 21 24 12_c432aca5](https://github.com/user-attachments/assets/b62d9738-a70a-4876-af28-0a12f5c52287)
![WhatsApp Image 2025-08-25 at 21 24 10_d4da5030](https://github.com/user-attachments/assets/058fb43c-1acc-47fe-8b92-f2b1a13caa46)
![WhatsApp Image 2025-08-25 at 21 24 16_cedbc7da](https://github.com/user-attachments/assets/f0b7d02c-3dac-4130-b1ec-5159abb285d9)
![WhatsApp Image 2025-08-25 at 21 24 16_5a384844](https://github.com/user-attachments/assets/23bc1415-5fdd-43db-975d-03ced451c60f)
![WhatsApp Image 2025-08-25 at 21 24 15_17120e64](https://github.com/user-attachments/assets/20f04255-f7ae-46bc-8cb9-b097f5db9234)
![WhatsApp Image 2025-08-25 at 21 24 14_e7364383](https://github.com/user-attachments/assets/6956f418-d4f7-4984-ab24-6f1180cda1f0)
![WhatsApp Image 2025-08-25 at 21 24 07_a681e5d3](https://github.com/user-attachments/assets/06c5fd3d-e1a5-450f-8eb9-92e224061f16)
![WhatsApp Image 2025-08-25 at 21 24 13_f39f5aa9](https://github.com/user-attachments/assets/bccaad5f-262b-4dfe-8f3b-2c56695a4ed3)
![WhatsApp Image 2025-08-25 at 21 24 13_f39f5aa9](https://github.com/user-attachments/assets/f9933cab-d5bd-4604-a83a-85757fde6a76)
![WhatsApp Image 2025-08-25 at 21 24 05_68c8064e](https://github.com/user-attachments/assets/777edf40-911e-4935-84e3-ddeff50aab00)
![WhatsApp Image 2025-08-25 at 21 24 14_e7364383](https://github.com/user-attachments/assets/3345c4b3-054a-4a93-8828-5606ab0f926b)


SocialLearningApp/
│
├── app/src/main/java/com/example/sociallearning/
│   ├── auth/        # Login & Register activities
│   ├── quiz/        # Quiz module
│   ├── tasks/       # Task manager module
│   ├── chat/        # Chat module
│   ├── profile/     # Profile screen
│   └── adapters/    # RecyclerView adapters

├── app/google-services.json   # Firebase config
Chat

Profile (quiz history, tasks count, user info)
