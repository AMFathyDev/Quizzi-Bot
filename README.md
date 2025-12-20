# 🧠 AI Quiz Game App

An AI-powered quiz game built in-house using **Gemini AI**, featuring real-time question generation, answer validation, and advanced performance analytics.

---

## 🚀 Overview

This application is an AI-powered quiz game where users can:
- Play quizzes generated dynamically by AI
- Choose categories, difficulty levels, number of questions, and time per question
- Get instant answer validation with explanations
- Track detailed statistics and performance over time

The app is built using **Flutter** with **Firebase** as the backend and **Gemini AI** for question generation and answer validation.

---

## 🎮 How It Works

1. Tap **Play Now**
2. Select:
   - Main Category
   - Subcategory
   - Difficulty Level
   - Number of Questions
   - Time per Question
3. Start playing
4. Answer AI-generated questions
5. Get instant feedback (correct / wrong + explanation)
6. View game results and detailed analytics after finishing

---

## 📸 Demo Preview

![image alt](https://github.com/AMFathyDev/Quizzi-Bot/blob/main/Quizzi%20Bot%20(1).png)

## 🎥 Demo Video

[▶ Watch Demo](https://drive.google.com/file/d/1HqfmWHffYfUj4QlOrY3909DDX9tgcSvZ/view?usp=sharing)

---

## ✨ Features

### 🧪 AI-Powered Quiz Generation
- 🤖 **Dynamic Question Creation**: AI generates unique questions based on the selected category and subcategory  
- ✅ **Real-time Answer Validation**: Instant validation with clear explanations  
- 📊 **Performance Analytics**: Detailed statistics after each quiz session  
- 🎯 **Adaptive Difficulty**: Four levels — Easy, Medium, Hard, Expert  
- ⏱️ **Custom Timer**: Set time per question from 10 to 60 seconds  

---

### 🎮 Game Modes

#### ▶️ Play Now Mode
- 🗂️ Category Selection → Subcategory → Difficulty → Question Count → Timer → Play  
- 🏷️ **8+ Main Categories** (Science, History, Sports, etc.)  
- 🧩 **Multiple Subcategories** per main category  
- ⚙️ **Full Customization**: Control every aspect of the quiz  
- 🏆 **Real-time Scoring**: Instant feedback after each question  

#### ✍️ Create Your Own Quiz
- 📝 Enter any topic → AI generates questions instantly  
- 🎯 Fully customizable (difficulty, question count, timer)  
- 💾 Save custom quizzes and replay them anytime  

---

### 👤 User Experience
- 🔐 Secure Authentication (Firebase Auth – Email & Password)  
- 📈 Comprehensive dashboard to track quiz statistics  
- 🏅 Achievements system with badges  
- 🌐 Bilingual support (English & Arabic with RTL)  
- 🔔 Smart notifications using Firebase Cloud Messaging  
- 🎨 Modern UI with glassmorphism and smooth animations  

---

### 📊 Advanced Analytics
- 📊 Accuracy rate (percentage of correct answers)  
- ⏱️ Average response time per question  
- 📈 Progress tracking over time  
- 🏆 Category-based performance breakdown  
- 📋 Full game history review  

---

### ⚙️ Customization Options
- ⏰ Timer settings: 10s, 20s, 30s, 45s, 60s  
- 🔢 Question count: 5, 10, 15, or 20  
- 🎚️ Difficulty levels: Easy, Medium, Hard, Expert  
- 🌐 Language selection: English / Arabic  

---

## 🛠️ Tech Stack

### 📱 Frontend
- **Flutter** – Cross-platform mobile development
- **Dart** – Programming language
- **Cupertino Icons** – iOS-style icons
- **Flutter ScreenUtil** – Responsive UI across all screen sizes
- **Glassmorphism UI** – Modern design with smooth animations
- **Flutter SVG** – SVG rendering
- **Cached Network Image** – Image caching & optimization
- **Flutter Markdown** – Render formatted markdown content

---

### 🧠 AI & Intelligence
- **Gemini AI (flutter_gemini)** – AI-powered quiz & dynamic question generation
- **AI Answer Validation** – Instant validation with explanations
- **Adaptive Difficulty System** – Smart difficulty scaling

---

### 🔄 State Management
- **Flutter BLoC** – Predictable and scalable state management
- **Equatable** – Efficient state comparison

---

### ☁️ Backend & Data Storage (Firebase)
- **Firebase Core** – Firebase initialization
- **Firebase Authentication** – Email & Google sign-in
- **Cloud Firestore** – Real-time database for quizzes, stats, and user data
- **Firebase Storage** – Store media & assets
- **Firebase Cloud Messaging (FCM)** – Push notifications

> 📦 All user data, quiz history, analytics, and custom quizzes are securely stored using Firebase services.

---

### 🌍 Localization & Accessibility
- **Easy Localization** – Multi-language support
- **Intl** – Date, time, and number formatting
- **RTL Support** – Full Arabic (RTL) support

---

### 📊 Analytics & Media
- **FL Chart** – Performance analytics & charts
- **Audioplayers** – Audio feedback & sounds

---

### ⚙️ UI Components & Utilities
- **Dropdown Button 2** – Advanced dropdowns
- **Flutter Switch** – Custom toggle switches

---

### 🧪 Dev Tools
- **Flutter Launcher Icons** – App icon generation for Android & iOS


---
##   Structure
```text
lib/
├── core/
│   ├── di/
│   ├── helpers/
│   │   ├── fade_navigator.dart
│   │   ├── navigate_with_slide_transition.dart
│   │   ├── spacing.dart
│   │   └── trans_parent_status_bar.dart
│   ├── network/
│   │   └── auth_service.dart
│   ├── theming/
│   │   ├── app_colors.dart
│   │   └── styles.dart
│   └── widgets/
│       ├── app_background.dart
│       ├── arrow_and_title.dart
│       ├── custom_button.dart
│       ├── glass_button.dart
│       ├── main_layout.dart
│       ├── stroked_text.dart
│       ├── subcategory_glass_button.dart
│       ├── tickets_slider.dart
│       ├── user_avatar.dart
│       └── user_data.dart
├── features/
│   ├── home/
│   │   └── presentation/
│   │       ├── screens/
│   │       │   └── home_screen.dart
│   │       └── widgets/
│   │           ├── appbar_home.dart
│   │           ├── home_body.dart
│   │           └── quiz_intro_card_home.dart
│   ├── notification/
│   │   └── presentation/
│   │       ├── screens/
│   │       │   └── notification_screen.dart
│   │       └── widgets/
│   │           ├── notification_body.dart
│   │           ├── notification_card.dart
│   │           ├── notification_collapsed_view.dart
│   │           ├── notification_expanded_view.dart
│   │           └── notification_top_area.dart
│   ├── onboarding/
│   │   └── presentation/
│   │       ├── screens/
│   │       │   ├── splash_screen.dart
│   │       │   └── welcome_screen.dart
│   │       └── widgets/
│   │           ├── splash_widgets/
│   │           │   ├── language_selector/
│   │           │   │   ├── language_bottom_sheet.dart
│   │           │   │   ├── language_option_title.dart
│   │           │   │   └── language_selector_button.dart
│   │           │   ├── splash_body.dart
│   │           │   ├── splash_bot_image.dart
│   │           │   ├── splash_bottom_section.dart
│   │           │   └── splash_title_section.dart
│   │           └── welcome_widgets/
│   ├── one_quiz/
│   │   └── presentation/
│   │       ├── screens/
│   │       │   └── one_quiz_screen.dart
│   │       └── widgets/
│   │           ├── example_card.dart
│   │           ├── one_quiz_body.dart
│   │           └── svg_with_text.dart
│   ├── play_now/
│   │   ├── logic/
│   │   │   └── question_screen/
│   │   │       ├── question_cubit.dart
│   │   │       └── question_state.dart
│   │   └── presentation/
│   │       ├── screens/
│   │       │   ├── category_screen.dart
│   │       │   ├── choose_level_screen.dart
│   │       │   ├── question_complete_screen.dart
│   │       │   ├── question_screen.dart
│   │       │   └── quiz_settings_screen.dart
│   │       └── widgets/
│   │           ├── category/
│   │           │   ├── category_body.dart
│   │           │   ├── category_logic_mixin.dart
│   │           │   ├── sub_category_item.dart
│   │           │   ├── subcategory_bottom_sheet.dart
│   │           │   └── subcategory_helper.dart
│   │           ├── complete/
│   │           │   ├── appbar_complete_screen.dart
│   │           │   ├── complete_auction_buttons.dart
│   │           │   ├── progress_bar.dart
│   │           │   ├── question_complete_body.dart
│   │           │   ├── rating_section.dart
│   │           │   ├── stat_row.dart
│   │           │   ├── stats_card.dart
│   │           │   └── success_logo.dart
│   │           ├── levels/
│   │           │   └── choose_level_body.dart
│   │           ├── question/
│   │           │   ├── header_question_screen.dart
│   │           │   ├── question_content.dart
│   │           │   ├── question_error_screen.dart
│   │           │   ├── question_loading_screen.dart
│   │           │   ├── question_option_button.dart
│   │           │   ├── question_options_list.dart
│   │           │   ├── question_timer.dart
│   │           │   └── question_view.dart
│   │           └── settings/
│   │               ├── quiz_settings_header.dart
│   │               ├── quiz_settings_sections.dart
│   │               └── settings_section_widget.dart
│   ├── profile/
│   │   └── presentation/
│   │       ├── screens/
│   │       │   └── profile_screen.dart
│   │       └── widgets/
│   │           ├── achievement_card.dart
│   │           ├── profile_body.dart
│   │           ├── profile_top_area.dart
│   │           ├── user_achievements_section.dart
│   │           ├── user_activity_chart.dart
│   │           └── user_statistics_section.dart
│   └── settings/
│       └── presentation/
│           ├── screens/
│           │   └── settings_screen.dart
│           └── widgets/
│               ├── custom_dropdown_container.dart
│               ├── custom_settings_item.dart
│               ├── settings_body.dart
│               └── settings_top_area.dart
├── firebase_options.dart
├── main.dart
└── my_app.dart
