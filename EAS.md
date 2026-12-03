# EMERGENCY-ALERT-SYSTEM
ALERT SYSTEM

import tkinter as tk
from tkinter import messagebox, simpledialog
import json
import os
import webbrowser
import urllib.parse

CONTACT_FILE = "contacts.json"


# Load contacts
def load_contacts():
    if os.path.exists(CONTACT_FILE):
        with open(CONTACT_FILE, "r") as file:
            return json.load(file)
    return []


# Save contacts
def save_contacts():
    with open(CONTACT_FILE, "w") as file:
        json.dump(contacts, file, indent=4)


contacts = load_contacts()


# Add contact
def add_contact():
    name = simpledialog.askstring("Contact", "Enter contact name:")
    if not name:
        return

    phone = simpledialog.askstring(
        "Contact", "Enter phone number (with country code):"
    )
    if not phone:
        return

    email = simpledialog.askstring("Contact", "Enter email address:")
    if email is None:
        return

    contact = {
        "name": name,
        "phone": phone,
        "email": email
    }

    contacts.append(contact)
    save_contacts()
    refresh_contacts()

    messagebox.showinfo("Success", "Contact saved successfully!")


# Refresh contact list
def refresh_contacts():
    contact_list.delete(0, tk.END)

    for contact in contacts:
        contact_list.insert(
            tk.END,
            f"{contact['name']} - {contact['phone']}"
        )


# Delete contact
def delete_contact():
    selected = contact_list.curselection()

    if not selected:
        messagebox.showwarning("Warning", "Select a contact first.")
        return

    index = selected[0]
    del contacts[index]

    save_contacts()
    refresh_contacts()


# Send distress alert
def send_alert():
    selected = contact_list.curselection()

    if not selected:
        messagebox.showwarning(
            "Warning", "Select at least one emergency contact."
        )
        return

    message = message_entry.get("1.0", tk.END).strip()
    location = location_entry.get().strip()

    if not message:
        messagebox.showwarning(
            "Warning", "Enter your emergency message."
        )
        return

    if location:
        message += "\nLocation: " + location

    encoded_message = urllib.parse.quote(message)

    channels = []

    if sms_var.get():
        channels.append("SMS")

    if whatsapp_var.get():
        channels.append("WhatsApp")

    if email_var.get():
        channels.append("Email")

    if not channels:
        messagebox.showwarning(
            "Warning", "Select at least one communication channel."
        )
        return

    for index in selected:

        contact = contacts[index]

        phone = contact["phone"].replace("+", "").replace(" ", "")

        # SMS
        if sms_var.get():
            sms_url = f"sms:{phone}?body={encoded_message}"
            webbrowser.open(sms_url)

        # WhatsApp
        if whatsapp_var.get():
            whatsapp_url = (
                f"https://wa.me/{phone}?text={encoded_message}"
            )
            webbrowser.open(whatsapp_url)

        # Email
        if email_var.get() and contact["email"]:
            email_url = (
                f"mailto:{contact['email']}"
                f"?subject=EMERGENCY%20DISTRESS%20ALERT"
                f"&body={encoded_message}"
            )
            webbrowser.open(email_url)

    messagebox.showinfo(
        "Emergency Alert",
        "Emergency messages have been prepared.\n"
        "Complete sending in each opened application."
    )


# Main application window
root = tk.Tk()

root.title("EMERGENCY DISTRESS ALERT SYSTEM")
root.geometry("750x720")
root.configure(bg="#101820")

# Header
header = tk.Label(
    root,
    text="EMERGENCY DISTRESS ALERT SYSTEM",
    font=("Arial", 19, "bold"),
    bg="#101820",
    fg="white"
)
header.pack(pady=15)

# Contact section
tk.Label(
    root,
    text="EMERGENCY CONTACTS",
    font=("Arial", 12, "bold"),
    bg="#101820",
    fg="white"
).pack()

contact_list = tk.Listbox(
    root,
    selectmode=tk.MULTIPLE,
    width=65,
    height=8,
    font=("Arial", 11),
    bg="white"
)
contact_list.pack(pady=10)

refresh_contacts()

# Contact buttons
button_frame = tk.Frame(root, bg="#101820")
button_frame.pack()

tk.Button(
    button_frame,
    text="ADD CONTACT",
    command=add_contact,
    bg="#008CBA",
    fg="white",
    width=18
).pack(side=tk.LEFT, padx=5)

tk.Button(
    button_frame,
    text="DELETE CONTACT",
    command=delete_contact,
    bg="#555555",
    fg="white",
    width=18
).pack(side=tk.LEFT, padx=5)

# Location
tk.Label(
    root,
    text="YOUR LOCATION:",
    bg="#101820",
    fg="white",
    font=("Arial", 11, "bold")
).pack(pady=8)

location_entry = tk.Entry(root, width=65, font=("Arial", 11))
location_entry.pack()

# Message
tk.Label(
    root,
    text="EMERGENCY MESSAGE:",
    bg="#101820",
    fg="white",
    font=("Arial", 11, "bold")
).pack(pady=8)

message_entry = tk.Text(
    root,
    width=65,
    height=5,
    font=("Arial", 11)
)
message_entry.pack()

message_entry.insert(
    "1.0",
    "EMERGENCY! I NEED IMMEDIATE ASSISTANCE. "
    "Please contact me or send help immediately."
)

# Communication channels
tk.Label(
    root,
    text="SELECT COMMUNICATION CHANNELS",
    bg="#101820",
    fg="white",
    font=("Arial", 11, "bold")
).pack(pady=10)

sms_var = tk.BooleanVar(value=True)
whatsapp_var = tk.BooleanVar(value=True)
email_var = tk.BooleanVar(value=True)

channel_frame = tk.Frame(root, bg="#101820")
channel_frame.pack()

tk.Checkbutton(
    channel_frame,
    text="SMS",
    variable=sms_var,
    bg="#101820",
    fg="white",
    selectcolor="#101820"
).pack(side=tk.LEFT, padx=15)

tk.Checkbutton(
    channel_frame,
    text="WhatsApp",
    variable=whatsapp_var,
    bg="#101820",
    fg="white",
    selectcolor="#101820"
).pack(side=tk.LEFT, padx=15)

tk.Checkbutton(
    channel_frame,
    text="Email",
    variable=email_var,
    bg="#101820",
    fg="white",
    selectcolor="#101820"
).pack(side=tk.LEFT, padx=15)


# SOS BUTTON
sos_button = tk.Button(
    root,
    text="SOS - SEND DISTRESS ALERT",
    command=send_alert,
    font=("Arial", 17, "bold"),
    bg="red",
    fg="white",
    activebackground="darkred",
    width=35,
    height=2
)

sos_button.pack(pady=25)

# Footer
tk.Label(
    root,
    text="Emergency Response Application | Developed by CHIMA ONUMAH with Python",
    bg="#101820",
    fg="white",
    font=("Arial", 9)
).pack(pady=5)

root.mainloop()
