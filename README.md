# Project Name: Hospital Management System

## Introduction: 
The Hospital Management System is a web-based application used to manage hospital activities. patients can register, book appointment and view prescriptions. Doctors can manage patient records and give prescriptions. Admin can manage doctors and hospital details.

## Stakeholders
1. Patients
2. Admin
3. Doctor
4. Receptionist
5. Development Team
6. System Testor

## User Story
| ID | User Story |
| US-1 | As a patient, I want to register so that I can book appointments. |
| US-2 | As a patient, I want to book an appointment with a doctor so that I can receive medical consultation |
| US-3 | As a patient, I want to view available doctors and their schedules so that I can select a suitable appointment time |
| US-4 | As a patient, I want to view patient medical records so that I can provide appropriate treatment |
| US-5 | As a doctor, I want to add, edit and delete doctor detail so that I can manage hospital staff |
| US-6 | As a doctor, I want to prescriptions so that patients can view their prescribed medicines |
| US-7 | As a receptionist, I want to generate patient bills so that patient can complete their payments |
| US-8 | As a patient, I want to cancel my appointment so that I can manage my schedule visit |

## Acceptance criteria 

### US-01: Patient registration
-**Given:** A patient on the registration page 
-**When:** The patient enters valid details
-**Then:** The system create patient account 

### US-02: Appointment booking
-**Given:** Patient is logged into the system
-**When:** The patient selects a doctor and confirm the appointment
-**Then:** The system books the appointment 

### US-03: View available doctors
-**Given:** A patient is on the appointment booking page 
-**When:** The patient select department for doctor 
-**Then:** The system display matching doctors

### US-04: View patient medical record
-**Given:** Doctor is logged into the doctor dashboard 
-**When:** The doctor selects an assigned patient
-**Then:** The system displays the patient medical history

### US-05: Manage doctor details 
-**Given:** An admin is logged into the admin dashboard 
-**When:** The admin adds, edits and deletes doctor details 
-**Then:** The system update doctor information in database

### US-06: Add prescription
-**Given:** Doctor has selected patient for consultation
-**When:** Doctor enters medicine names, treatment instruction
-**Then:** The system saves prescriptions makes it available to patients 

### US-07: Generate patient bill
-**Given:** Receptionist is logged into system
-**When:** The receptionist selects patient and enters consultation and treatment charges
-**Then:** System calculate total amount and generate bill

## Definition of ready(DoR)
- Description is clear
- Story is estimated
- Dependencies are identified
- Story is prioritized

## Definition of done(DoD)
- Coding is completed
- Code is reviewed
- Unit testing is completed
- Quality testing is passed
- Documentation is updated
- Feature is deployed to staging
