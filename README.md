# 🚖 CabZab – Premium Cab Booking Platform

CabZab is a modern, responsive cab-booking web platform designed to make travel booking simple and convenient. The platform provides **Shared Cab** and **Private Car** services with dedicated booking interfaces, route selection, passenger management, scheduling, fare calculation, and WhatsApp-based booking confirmation.

The project focuses on providing a premium user experience through a responsive interface, animated UI components, interactive booking forms, and convenient communication options.

---

## ✨ Features

### 🚕 Shared Cab Booking

* Kanpur ↔ Lucknow shared cab service
* Fixed fare of **₹200 per person**
* Passenger selection from **1–8 passengers**
* Route-based departure times
* Date and time selection
* Dynamic total fare calculation
* WhatsApp booking confirmation
* Simulated live cab tracking
* ETA display

### 🚗 Private Car Booking

* Travel anywhere in India from Kanpur
* Pickup and destination selection
* Journey date and time selection
* Passenger selection
* Three car categories:

  * Hatchback – 4 Seater
  * Sedan – 4–5 Seater
  * SUV – 6–7 Seater
* WhatsApp booking
* Direct "Call Now" functionality

### 📱 Responsive Interface

* Mobile-friendly navigation
* Responsive layouts for different screen sizes
* Interactive booking forms
* Animated UI components
* Premium glassmorphism-inspired design
* Smooth page transitions and hover effects

### 📞 Contact & Communication

* Contact form
* WhatsApp integration
* Direct phone-call functionality
* 24/7 availability information

---

## 🛠️ Technologies Used

| Technology       | Purpose                           |
| ---------------- | --------------------------------- |
| **HTML5**        | Website structure                 |
| **CSS3**         | Custom styling and animations     |
| **JavaScript**   | Interactivity and booking logic   |
| **Tailwind CSS** | Responsive UI development         |
| **Font Awesome** | Icons and visual elements         |
| **WhatsApp API** | Booking and enquiry communication |

The project uses Tailwind CSS and Font Awesome through CDN resources.

---

## 📂 Project Structure

```text
CabZab/
│
├── index.html
├── CZ logo.png
└── README.md
```

---

## 🔄 How It Works

### Shared Cab

1. Select the **Shared Cab** service.
2. Choose the route.
3. Select the journey date and time.
4. Select the number of passengers.
5. Enter your name and phone number.
6. The total fare is calculated automatically.
7. Confirm the booking through WhatsApp.

The shared-cab booking logic calculates the fare using the number of passengers multiplied by the ₹200 per-person fare.

### Private Car

1. Select **Private Car**.
2. Enter pickup and destination locations.
3. Select journey date and time.
4. Select the number of passengers.
5. Choose a car type.
6. Enter your contact information.
7. Book through WhatsApp or use the **Call Now** option.

---

## 🕐 Shared Cab Schedule

### Kanpur → Lucknow

* 12:00 PM
* 6:00 PM

### Lucknow → Kanpur

* 3:00 PM
* 8:00 PM

These schedules and the ₹200 shared-cab price are implemented directly in the project.

---

## 📸 Project Highlights

### Home Page

The homepage presents the CabZab brand, shared-cab offer, booking CTA, and available services.

### Shared Cab

Includes route selection, scheduling, passenger selection, fare calculation, and WhatsApp booking.

### Private Car

Provides pickup/drop selection, scheduling, passenger management, and Hatchback, Sedan, and SUV options.

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

### 2. Open the Project

Open the project folder in **VS Code**, **IntelliJ IDEA**, or any preferred code editor.

### 3. Run the Website

Since CabZab is a frontend project, no backend server or database setup is required for the current implementation.

Simply open:

```text
index.html
```

in a web browser.

For the best development experience, you can also use the **Live Server** extension in VS Code.

---

## 📱 WhatsApp Integration

CabZab generates booking messages automatically and opens WhatsApp with the booking details.

For shared cab bookings, the generated message includes:

* Route
* Date
* Time
* Number of passengers
* Customer name
* Phone number
* Total fare

For private bookings, the message includes pickup, destination, date, time, passengers, name, and phone number.

---

## 🎯 Project Objectives

* Provide a simple online cab-booking interface.
* Make shared and private cab booking easier.
* Provide responsive access across desktop and mobile devices.
* Automate booking communication through WhatsApp.
* Implement dynamic fare calculation for shared rides.
* Provide an interactive and visually engaging user experience.

---

## 🔮 Future Improvements

Possible future improvements include:

* User authentication and account management
* Backend database integration
* Online payment gateway
* Real-time GPS tracking
* Driver registration and management
* Booking history
* Automated booking confirmations
* Admin dashboard
* Real-time cab availability
* Dynamic pricing based on distance and demand
* Google Maps integration

---

## 👨‍💻 Developer

**Your Name**

Built as a web development project to demonstrate responsive frontend design, JavaScript functionality, interactive booking workflows, and third-party communication integration.

---

## 📄 License

This project is created for educational and development purposes.
