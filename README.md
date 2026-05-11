# cctv_device
# CCTV Complaint & Device Tracking System
# REQUIREMENTS FULFILLED:

1. Python + SQLite Database 
2. Customer Complaint Details (Name, Phone, Device, Issue, Status, Technician) 
3. Device Management (CCTV/NVR/Router, Model, Location, Date) 
4. Add Record 
5. Update Record   
6. Delete Record 
7. Search Record 
8. Display All Records 
9. Dashboard (Total/Pending/Resolved) 
10. Tkinter GUI 
11. Export to Excel/CSV 
12. Auto-generated Complaint ID 

# HOW TO RUN:
1. Run: python main.py
2. Dashboard will open automatically
3. Use menu buttons to navigate

# WORKFLOW:
1. Add Complaints with customer details
2. Add Devices with installation info
3. View all records in table
4. Update complaint status or full details
5. Update device information
6. Delete unwanted records
7. Search complaints by name/phone/ID
8. Export reports to CSV

# FILES:
main.py - Main GUI application
database.py - Database connection
complaint.py - Complaint CRUD operations
device.py - Device CRUD operations  
dashboard.py - Summary counts
report.py - CSV export functions

# DATABASE:
File: cctv_system.db
Tables: complaints, devices
