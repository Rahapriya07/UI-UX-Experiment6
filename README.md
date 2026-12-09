# UI-UX-Experiment6

## UX Design – Ideation, User Stories, Scenarios, Flow Mapping and Information Architecture

## Aim

To apply UX design techniques such as ideation, user stories, scenario creation, task flow mapping, and information architecture to understand user needs and design clear, user-friendly digital experiences.

## Problem Selected

**Hospital Appointment Booking**

Patients may find it difficult to book hospital appointments because of long waiting times, unclear doctor availability, and complicated booking processes.

---

## Algorithm / Procedure

1. Identify a real-world UX problem: booking a hospital appointment.
2. Conduct a Crazy 8s ideation exercise and generate eight low-fidelity ideas.
3. Create user personas and write at least five user stories.
4. Select one user story and develop a scenario describing the user's context, tasks, and emotions.
5. Map the steps involved in booking an appointment using a task flow diagram.
6. Select a sample website (University Website) and perform open card sorting.
7. Group related cards into categories and propose an information architecture.
8. Review the outputs and summarize the results.

---

## 1. Ideation – Crazy 8s

**Technique:** Crazy 8s

Crazy 8s is a rapid ideation technique in which eight ideas are generated within eight minutes.

### Eight Low-Fidelity Ideas

1. Simple Home Screen – Display booking, doctors and departments.
2. Doctor Search – Search doctors by specialization.
3. Slot Selection – Display available dates and time slots.
4. Instant Confirmation – Show booking details after confirmation.
5. Appointment Reminders – Send reminders before appointments.
6. Online Consultation – Provide video consultation facilities.
7. Booking History – Display previous and upcoming appointments.
8. Easy Rescheduling – Allow patients to cancel or reschedule appointments.

### Outcome

The Crazy 8s exercise generated eight possible solutions to improve the hospital appointment booking experience.

---

## 2. Creating User Stories

### User Personas

- Student – Needs to book appointments around college hours.
- Working Professional – Needs flexible appointment timings.
- Senior Citizen – Needs a simple and easy-to-use interface.
- Patient – Needs to track appointments and find suitable doctors.

### User Stories

| No. | User Story |
|---|---|
| 1 | As a patient, I want to search for doctors by specialization, so that I can find the right doctor. |
| 2 | As a student, I want to view available appointment slots, so that I can choose a convenient time. |
| 3 | As a working professional, I want to reschedule appointments, so that I can manage unexpected schedule changes. |
| 4 | As a senior citizen, I want a simple booking interface, so that I can book appointments without confusion. |
| 5 | As a patient, I want to receive appointment reminders, so that I do not miss my scheduled consultation. |
| 6 | As a patient, I want to view my booking history, so that I can track previous consultations. |

### Outcome

User stories help identify user needs and understand the features required in the application.

---

## 3. Creating Scenarios

### Selected User Story

As a student, I want to view available appointment slots, so that I can choose a convenient time.

### User Persona

- Name: Arun
- Age: 21
- Occupation: College Student
- Goal: Book a hospital appointment at a convenient time.

### Scenario

Arun experiences a health issue during his examination week. Since he has a busy college schedule, he wants to book a doctor's appointment without visiting the hospital.

He opens the hospital appointment application on his smartphone. Initially, he feels slightly confused about selecting the correct department. He searches for a general physician and views the available doctors.

After selecting a doctor, he checks the available dates and time slots. He chooses an evening appointment that fits his college schedule, enters his details, and confirms the booking.

Finally, he receives a confirmation notification. Arun feels relaxed and satisfied because he successfully booked an appointment without waiting in a long queue.

### Emotional Journey

| Stage | Emotion |
|---|---|
| Before booking | Worried |
| Searching for doctor | Confused |
| Selecting time slot | Hopeful |
| Confirming appointment | Confident |
| After booking | Relaxed and satisfied |

### Outcome

The scenario explains the user's real-life experience, tasks and emotional states while using the application.

---

## 4. Flow Diagrams / Flow Mapping

**Selected Task:** Booking a Hospital Appointment.

### Task Flow Diagram

```mermaid
flowchart TD
    A([Start]) --> B[Open Hospital App]
    B --> C[Login / Register]
    C --> D[Search for Doctor]
    D --> E[Select Doctor]
    E --> F{Slot Available?}
    F -- Yes --> G[Select Date and Time]
    G --> H[Enter Patient Details]
    H --> I[Confirm Booking]
    I --> J([Booking Successful])
    F -- No --> K[Choose Another Slot]
    K --> L[Check Availability Again]
    L --> F
```

### Symbols Used

| Symbol | Meaning |
|---|---|
| Oval | Start / End |
| Rectangle | Process / Action |
| Diamond | Decision |
| Arrow | Direction of Flow |

### Outcome

The flow diagram represents the complete appointment booking process, including the alternative path when a selected slot is unavailable.

---

## 5. Information Architecture (IA)

**Example Selected:** University Website

**Technique:** Open Card Sorting

Information Architecture organizes website content into meaningful categories so users can easily find information.

Open card sorting allows users to group related information and create their own category names.

### Cards Used

- Home
- About Us
- Admissions
- Courses
- Departments
- Faculty
- Academic Calendar
- Examination Results
- Library
- Placement Cell
- Events
- Contact Us

### Card Sorting Results

| Category | Cards Grouped |
|---|---|
| General Information | Home, About Us, Contact Us |
| Academics | Courses, Departments, Faculty, Academic Calendar |
| Admissions | Admissions |
| Student Services | Library, Examination Results |
| Campus Life | Events |
| Career Services | Placement Cell |

### Proposed Website Structure

```mermaid
flowchart TD
    A[University Website]
    A --> B[General Information]
    A --> C[Academics]
    A --> D[Admissions]
    A --> E[Student Services]
    A --> F[Campus Life]
    A --> G[Career Services]

    B --> B1[Home]
    B --> B2[About Us]
    B --> B3[Contact Us]

    C --> C1[Courses]
    C --> C2[Departments]
    C --> C3[Faculty]
    C --> C4[Academic Calendar]

    D --> D1[Admission Details]
    E --> E1[Library]
    E --> E2[Examination Results]
    F --> F1[Events]
    G --> G1[Placement Cell]
```

### Outcome

<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/1a857e83-1996-4c53-9614-65e3a198d48f" />


## Result

The UX design experiment was completed by applying Crazy 8s ideation, creating user stories, developing user scenarios, designing a task flow diagram, and performing open card sorting.

## Conclusion

This experiment demonstrates how UX design techniques help understand user needs, generate creative ideas, organize information and create simple, efficient and user-friendly digital experiences.
