# Hospital Patient Queue Management System

A Python-based command-line application for managing patient queues in a hospital using Object-Oriented Programming principles.

## 🚀 Quick Start

### Prerequisites
- Python 3.x installed on your system

### Running the Application
```bash
python main.py
```

## 📋 Features

The system automatically generates sample data and provides a menu with these options:

1. **Add new patients** - Add patients to specializations
2. **Print all patients** - View all patients in all specializations  
3. **Get next patient** - Get the next patient from a specific specialization
4. **Remove a leaving patient** - Remove a patient by name
5. **End the program** - Exit the application

## 👥 How to Use

### Adding Patients
- **Specialization**: Enter any medical specialty (e.g., "Cardiology", "Emergency", "Surgery")
- **Patient Name**: Enter the patient's name
- **Status**: Choose urgency level:
  - `0` = Normal
  - `1` = Urgent  
  - `2` = Super-Urgent

### Patient Priority
Patients are automatically sorted by urgency:
- Super-Urgent patients are served first
- Urgent patients are served second
- Normal patients are served last

## 🏗️ Project Structure

- `main.py` - Application entry point
- `operations_manager.py` - Main interface and menu system
- `patient.py` - Patient class definition
- `specialization.py` - Specialization class for queue management
- `utility.py` - Helper functions and data generation

## 💡 Example Usage

```
Enter specialization: Cardiology
Enter patient name: John Smith
Enter status (0 normal / 1 urgent / 2 super urgent): 1
```

The system will create a "Specialization Cardiology" and add John Smith as an urgent patient.

