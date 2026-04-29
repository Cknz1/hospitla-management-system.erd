erd.md
```mermaid
erDiagram

PATIENT ||--o{ APPOINTMENT : schedules
DOCTOR ||--o{ APPOINTMENT : handles
DEPARTMENT ||--o{ DOCTOR : employs
DEPARTMENT ||--o{ SERVICE : offers
APPOINTMENT ||--o| MEDICAL_RECORD : results_in
APPOINTMENT ||--|| BILLING : generates
APPOINTMENT ||--o{ APPOINTMENT_SERVICE : includes
SERVICE ||--o{ APPOINTMENT_SERVICE : provided_as
PATIENT ||--o{ MEDICAL_RECORD : has
DOCTOR ||--o{ MEDICAL_RECORD : creates
PATIENT ||--o{ BILLING : receives
DOCTOR ||--o| DEPARTMENT : heads

PATIENT {
    int Patient_id
    string F_name
    string L_name
    string Phone_no
    string Email
    string Address
    date DOB
    int Age
    string Blood_group
    string Gender
}

DOCTOR {
    int Doctor_id
    string Name
    string Specialization
    string Phone_no
    string Email
    string License_no
    string Qualification
    int Years_of_experience
    int Dept_id
}

DEPARTMENT {
    int Dept_id
    string Dept_name
    string Location
    int No_of_doctors
    string Contact_number
}

APPOINTMENT {
    int Appointment_id
    date Date
    time Time
    string Status
    string Appointment_type
    string Reason
    int Patient_id
    int Doctor_id
}

SERVICE {
    int Service_id
    string Service_name
    string Service_type
    float Unit_price
    string Description
    int Dept_id
}

APPOINTMENT_SERVICE {
    int Appointment_id
    int Service_id
    int Quantity
}

MEDICAL_RECORD {
    int Record_id
    date Visit_date
    string Diagnosis
    string Treatment_plan
    string Prescribed_medications
    string Doctor_notes
    boolean Follow_up_required
    int Patient_id
    int Doctor_id
    int Appointment_id
}

BILLING {
    int Bill_id
    date Bill_date
    float Total_amount
    string Payment_status
    string Payment_method
    date Due_date
    int Patient_id
    int Appointment_id
}
```