## Project Introduction
This project is a practical software engineering project for the COMP2913 course in the 25/26 academic year. The objective is to develop an electric scooter rental management application tailored for city center scenarios. Utilizing a client-server architecture, the system supports both user-side self-service rentals and administrative operational management. The development follows a simplified Scrum agile methodology across 3 sprints to deliver a locally runnable Minimum Viable Product (MVP).

## Project Objectives
1. Implement core rental business processes, supporting user registration, booking, payment, feedback, and other full-process operations to meet daily scooter rental needs;
2. Develop administrative management functions, achieving operational capabilities such as scooter configuration, price management, revenue statistics, and feedback processing;
3. Meet non-functional requirements such as responsiveness, accessibility, and simultaneous use by multiple clients, ensuring stable operation and intuitive interaction;
4. Implement only simulated business processes (e.g., simulated payment, simulated email) without integrating real third-party services, using a local embedded database for data storage.

## Team Information
- **Team Name**: CozyCode
- **Roles & Responsibilities**:
  - **Development**: Ma Changyuan (Front-end development) (Resource Investigator + Shaper) and Wang Kongling (Back-end development) (Company worker + Monitor Evaluator)
  - **Tester**: Yang Juntao (Completer + Monitor Evaluator)
  - **Scrum Master**: Zhong Yuqi (Chair + TeamWorker)
  - **Documentation lead**: Zheng Haowen (Plant)

## Tech Stack
- **Server-side**: Java 21 (Spring Boot Framework) + Maven Build Tool
- **Client-side**: Native Static Tech Stack (HTML / CSS / JavaScript)
- **Database**: Mysql
- **Testing Tools**: Pytest (Unit Testing), Postman (API Testing)

## Product Backlog
This sprint (Sprint 1) prioritizes the delivery of the following 8 high-priority core features (MVP1):
1. User Registration and Account Management
2. User Login and Authentication
3. Browse Available Scooter List
4. Renting/Booking Scooters
5. Ending Rental and Fee Calculation
6. Admin Side: View Scooter Status
7. Admin Side: Set Pricing
8. Simulated Payment System Integration