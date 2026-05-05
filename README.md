# Random-Task-Generator-2
import tkinter as tk
from tkinter import ttk, messagebox
import random
import json
import os

HISTORY_FILE = "tasks.json"
DEFAULT_TASKS = [
    {"text": "Прочитать статью", "type": "учёба"},
    {"text": "Сделать зарядку", "type": "спорт"},
    {"text": "Написать отчёт", "type": "работа"},
    {"text": "Посмотреть обучающее видео", "type": "учёба"},
    {"text": "Разобрать почту", "type": "работа"},
    {"text": "Погулять на свежем воздухе", "type": "отдых"},
]

class TaskGeneratorApp:
    def __init__(self, root):
        self.root = root
        self.root.title("Генератор случайных задач")
        self.root.geometry("500x500")
        self.tasks = self.load_tasks()
        self.filter_var = tk.StringVar(value="все")
        self.setup_ui()

    def load_tasks(self):
        if os.path.exists(HISTORY_FILE):
            with open(HISTORY_FILE, 'r', encoding='utf-8') as f:
                return json.load(f)
        return DEFAULT_TASKS.copy()

    def save_tasks(self):
        with open(HISTORY_FILE, 'w', encoding='utf-8') as f:
            json.dump(self.tasks, f, ensure_ascii=False, indent=2)

    def setup_ui(self):
        self.current_task_label = tk.Label(
            self.root,
            text="Нажмите 'Сгенерировать задачу'",
            wraplength=450,
            justify="center",
            font=("Arial", 12)
        )
        self.current_task_label.pack(pady=10)

        generate_btn = tk.Button(
            self.root,
            text="Сгенерировать задачу",
            command=self.generate_task,
            bg="#4CAF50",
            fg="white",
            font=("Arial", 10, "bold")
        )
        generate_btn.pack(pady=5)

        filter_frame = tk.Frame(self.root)
        filter_frame.pack(fill=tk.X, pady=5)
        tk.Label(filter_frame, text="Фильтр:").pack(side=tk.LEFT)
        filter_combo = ttk.Combobox(
            filter_frame,
            textvariable=self.filter_var,
            values=["все", "учёба", "спорт", "работа", "отдых"],
            state="readonly"
        )
        filter_combo.pack(side=tk.RIGHT, fill=tk.X, expand=True)
        filter_combo.bind("<<ComboboxSelected>>", self.update_history_list)

        history_frame = tk.Frame(self.root)
        history_frame.pack(fill=tk.BOTH, expand=True, padx=10, pady=5)
        self.history_listbox = tk.Listbox(history_frame, height=10)
        self.history_listbox.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)
        scrollbar = tk.Scrollbar(history_frame)
        scrollbar.pack(side=tk.RIGHT, fill=tk.Y)
        self.history_listbox.config(yscrollcommand=scrollbar.set)
        scrollbar.config(command=self.history_listbox.yview)

        add_frame = tk.Frame(self.root)
        add_frame.pack(fill=tk.X, pady=5)
        self.new_task_entry = tk.Entry(add_frame, width=30)
        self.new_task_entry.pack(side=tk.LEFT, expand=True)
        add_btn = tk.Button(add_frame, text="Добавить задачу", command=self.add_new_task)
        add_btn.pack(side=tk.RIGHT)

        self.update_history_list()

    def generate_task(self):
        if not self.tasks:
            messagebox.showwarning("Предупреждение", "Список задач пуст! Добавьте новые задачи.")
            return
        selected_task = random.choice(self.tasks)
        self.current_task_label.config(
            text=f"Задача: {selected_task['text']}\nТип: {selected_task['type'].capitalize()}",
            bg="#f0f0f0",
            relief="solid"
        )
        self.update_history_list()

    def add_new_task(self):
        task_text = self.new_task_entry.get().strip()
        task_type = self.filter_var.get()

        if not task_text:
            messagebox.showerror("Ошибка", "Задача не может быть пустой!")
            return

        if task_type == "все":
            task_type = "прочее"

        new_task = {"text": task_text, "type": task_type}
        self.tasks.append(new_task)
        self.save_tasks()
        self.new_task_entry.delete(0, tk.END)
        self.update_history_list()

    def update_history_list(self, *args):
        self.history_listbox.delete(0, tk.END)
        filter_type = self.filter_var.get()

        for task in self.tasks:
            if filter_type == "все" or task["type"] == filter_type:
                self.history_listbox.insert(tk.END, f"{task['text']} ({task['type']})")

if __name__ == "__main__":
    root = tk.Tk()
    app = TaskGeneratorApp(root)
    root.mainloop()
