# Hospital Appointment & Queue Management System

from collections import deque
from datetime import datetime, timedelta

# -----------------------------
# Patient Model
# -----------------------------
class Patient:
    def __init__(self, name, age, department, token, time, emergency=False):
        self.name = name
        self.age = age
        self.department = department
        self.token = token
        self.time = time
        self.emergency = emergency
        self.consulted = False

    def __str__(self):
        status = "Consulted" if self.consulted else "Waiting"
        priority = "EMERGENCY" if self.emergency else "Normal"
        return f"{self.token} | {self.name} | {self.age} | {self.department} | {self.time.strftime('%H:%M')} | {priority} | {status}"


# -----------------------------
# Hospital System
# -----------------------------
class HospitalSystem:
    def __init__(self):
        self.doctors = {
            "General": deque(),
            "Cardiology": deque(),
            "Orthopedics": deque(),
            "ENT": deque()
        }
        self.token_counter = {dept: 1 for dept in self.doctors}
        self.start_time = datetime.strptime("09:00", "%H:%M")
        self.daily_records = []

    # -------------------------
    # Patient Registration
    # -------------------------
    def register_patient(self, name, age, department, emergency=False):
        token = f"{department[:2].upper()}{self.token_counter[department]}"
        self.token_counter[department] += 1

        est_time = self.start_time + timedelta(minutes=10 * len(self.doctors[department]))
        patient = Patient(name, age, department, token, est_time, emergency)

        if emergency:
            self.doctors[department].appendleft(patient)
        else:
            self.doctors[department].append(patient)

        self.daily_records.append(patient)
        return patient

    # -------------------------
    # Search System
    # -------------------------
    def search_patient(self, keyword):
        results = []
        for queue in self.doctors.values():
            for patient in queue:
                if keyword.lower() in patient.name.lower() or keyword == patient.token:
                    results.append(patient)
        return results

    # -------------------------
    # Consultation Tracking
    # -------------------------
    def mark_consulted(self, department):
        if self.doctors[department]:
            patient = self.doctors[department].popleft()
            patient.consulted = True
            return patient
        return None

    # -------------------------
    # Reports & Analytics
    # -------------------------
    def daily_summary(self):
        summary = {}
        for p in self.daily_records:
            summary[p.department] = summary.get(p.department, 0) + 1
        return summary

    # -------------------------
    # Display Queues
    # -------------------------
    def show_queues(self):
        for dept, queue in self.doctors.items():
            print(f"\n--- {dept} Queue ---")
            if not queue:
                print("No patients")
            for p in queue:
                print(p)


# -----------------------------
# Menu Driven Program
# -----------------------------
def main():
    system = HospitalSystem()

    while True:
        print("\nHospital Appointment & Queue Management System")
        print("1. Register Patient")
        print("2. Register Emergency Patient")
        print("3. Search Patient")
        print("4. Mark Consultation Complete")
        print("5. Show Doctor Queues")
        print("6. Daily OPD Summary")
        print("7. Exit")

        choice = input("Enter choice: ")

        if choice == '1':
            name = input("Name: ")
            age = int(input("Age: "))
            print("Departments:", list(system.doctors.keys()))
            dept = input("Department: ")
            p = system.register_patient(name, age, dept)
            print("Registered:", p)

        elif choice == '2':
            name = input("Name: ")
            age = int(input("Age: "))
            dept = input("Department: ")
            p = system.register_patient(name, age, dept, emergency=True)
            print("Emergency Registered:", p)

        elif choice == '3':
            key = input("Enter name or token: ")
            res = system.search_patient(key)
            for r in res:
                print(r)
            if not res:
                print("No record found")

        elif choice == '4':
            dept = input("Department: ")
            p = system.mark_consulted(dept)
            print("Consulted:", p.name if p else "Queue Empty")

        elif choice == '5':
            system.show_queues()

        elif choice == '6':
            print("Daily OPD Summary:")
            for d, c in system.daily_summary().items():
                print(d, "→", c, "patients")

        elif choice == '7':
            print("System Closed")
            break

        else:
            print("Invalid choice")


if __name__ == "__main__":
    main()
