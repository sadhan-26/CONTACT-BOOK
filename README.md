# CONTACT-BOOK
import tkinter as tk
from tkinter import messagebox

# Data storage
contacts = {}

def update_listbox():
    """Refreshes the display list."""
    listbox.delete(0, tk.END)
    for name, info in contacts.items():
        display_text = f"{name} | {info['phone']} | {info['email']}"
        listbox.insert(tk.END, display_text)

def add_contact():
    name = entry_name.get().strip()
    phone = entry_phone.get().strip()
    email = entry_email.get().strip()

    if name and phone and email:
        contacts[name] = {"phone": phone, "email": email}
        update_listbox()
        clear_entries()
    else:
        messagebox.showwarning("Input Error", "All fields are required!")

def delete_contact():
    try:
        selected_index = listbox.curselection()[0]
        selected_text = listbox.get(selected_index)
        name = selected_text.split(" | ")[0]
        
        del contacts[name]
        update_listbox()
    except IndexError:
        messagebox.showwarning("Selection Error", "Please select a contact to delete.")

def edit_contact():
    try:
        selected_index = listbox.curselection()[0]
        selected_text = listbox.get(selected_index)
        old_name = selected_text.split(" | ")[0]

        new_name = entry_name.get().strip()
        new_phone = entry_phone.get().strip()
        new_email = entry_email.get().strip()

        if new_name and new_phone and new_email:
            del contacts[old_name]
            contacts[new_name] = {"phone": new_phone, "email": new_email}
            update_listbox()
            clear_entries()
        else:
            messagebox.showinfo("Edit Mode", "Fill in all fields above, then click Update.")
    except IndexError:
        messagebox.showwarning("Selection Error", "Select a contact from the list first.")

def clear_entries():
    entry_name.delete(0, tk.END)
    entry_phone.delete(0, tk.END)
    entry_email.delete(0, tk.END)

# --- Main Window Setup ---
root = tk.Tk()
root.title("Python Contact Book")
root.geometry("450x550")

# UI Elements
tk.Label(root, text="Name:", font=('Arial', 10, 'bold')).pack(pady=(10, 0))
entry_name = tk.Entry(root, width=40)
entry_name.pack(pady=5)

tk.Label(root, text="Phone:", font=('Arial', 10, 'bold')).pack()
entry_phone = tk.Entry(root, width=40)
entry_phone.pack(pady=5)

tk.Label(root, text="Email:", font=('Arial', 10, 'bold')).pack()
entry_email = tk.Entry(root, width=40)
entry_email.pack(pady=5)

# Buttons
tk.Button(root, text="Add Contact", width=20, bg="#4CAF50", fg="white", command=add_contact).pack(pady=5)
tk.Button(root, text="Update Selected", width=20, command=edit_contact).pack(pady=5)
tk.Button(root, text="Delete Selected", width=20, bg="#f44336", fg="white", command=delete_contact).pack(pady=5)

# Listbox
listbox = tk.Listbox(root, width=60, height=15)
listbox.pack(pady=20, padx=10)

root.mainloop()
