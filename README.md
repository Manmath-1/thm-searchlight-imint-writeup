# 🔍 TryHackMe - Searchlight IMINT (Easy) Writeup

> A practical OSINT challenge focused on extracting real-world information from images using observation, reverse searching, and verification techniques.

---

## 📌 Overview

This room tests basic IMINT (Image Intelligence) skills.  
The goal is to identify locations, people, and details hidden within images.

Instead of relying only on tools, this challenge requires:
- Careful observation
- Smart searching
- Verifying findings using multiple sources

---

## 🛠️ Tools & Techniques Used

- 🔎 Google Reverse Image Search  
- 🗺️ Google Maps (Street View)  
- 📚 Wikipedia  
- 🌐 News Articles  
- 📱 Social Media (Facebook)  
- 🔍 Yandex (for alternative search attempts)

---

## 🧩 Tasks & Findings

---

### 📍 Task 2 – Street Identification

![Task2](images/task2.png)

- Observed visible sign in the image
- Extracted directly without search

**Answer:** `Carnaby Street`

---

### 🚇 Task 3 – Tube Station Details

![Task3-1](images/task3_1.png)
![Task3-2](images/task3_2.png)

- Used image search → landed on Wikipedia
- Verified details from reliable source

**Findings:**
- City → London  
- Station → Piccadilly Circus  
- Opened → 1906  
- Platforms → 4  

---

### ✈️ Task 4 – Airport Identification

![Task4-1](images/task4_1.png)
![Task4-2](images/task4_2.png)

- Reverse image → found video thumbnail
- Extracted airport code (YVR)

**Findings:**
- Vancouver International Airport  
- Canada  
- Richmond  

---

### ☕ Task 5 – Coffee Shop Investigation

![Task5-1](images/task5_1.png)
![Task5-2](images/task5_2.png)
![Task5-3](images/task5_3.png)
![Task5-4](images/task5_4.png)
![Task5-5](images/task5_5.png)

- Reverse search → Daily Record article  
- Used Google Maps + Street View to match angle  
- Extracted shop details from Maps & Facebook  

**Findings:**
- Blairgowrie  
- Allan Street  
- +44 7878 839128  
- theweecoffeeshop@aol.com  
- Cochrane  

---

### 🍽️ Task 6 – Restaurant & Person

![Task6-1](images/task6_1.png)
![Task6-2](images/task6_2.png)

- Reverse search → Tripadvisor  
- Context-based search → Bon Appetit  

**Findings:**
- Katz's Deli  
- Andrew Knowlton  

---

### 🦌 Task 7 – Sculpture Identification

![Task7-1](images/task7_1.png)
![Task7-2](images/task7_2.png)

- Reverse image → statue name  
- Explored VisitOslo manually using hint  

**Findings:**
- Rudolph the Chrome Nosed Reindeer  
- Kjersti Stensrud  

---

### ⚖️ Task 8 – Lady Justice

![Task8-1](images/task8_1.png)
![Task8-2](images/task8_2.png)
![Task8-3](images/task8_3.png)
![Task8-4](images/task8_4.png)
![Task8-5](images/task8_5.png)

- Reverse search → identified statue  
- Extracted location clue from article  
- Verified using Street View  

**Findings:**
- Lady Justice  
- Alexandria, Virginia  
- The Westin Alexandria Old Town  

---

### 🎥 Task 9 – Final Location (Video)

![Task9-1](images/task9_1.png)
![Task9-2](images/task9_2.png)
![Task9-3](images/task9_3.png)
![Task9-4](images/task9_4.png)
![Task9-5](images/task9_5.png)
![Task9-6](images/task9_6.png)
![Task9-7](images/task9_7.png)
![Task9-8](images/task9_8.png)

- Analyzed landmarks from video  
- Used Google Maps 360 view  
- Compared angles and positioning  

**Findings:**
- Novotel Singapore Clarke Quay  

---

## 🧠 Key Takeaways

- Observation is more powerful than tools  
- Small clues (codes, signs) can unlock everything  
- Street View is essential for verification  
- When stuck → change approach (don’t repeat blindly)  

---

## 🚀 Author

# Manmath Somure

**TryHackMe | OSINT | Cybersecurity**