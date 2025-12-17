import csv
from datetime import datetime

class ExpenseTracker:
    def __init__(self):
        self.expenses = []

    def add_expense(self, amount, category, description=""):
        expense = {
            "amount": amount,
            "category": category,
            "description": description,
            "date": datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        }
        self.expenses.append(expense)
        print(f"✅ Added expense: {amount} in {category}")

    def view_expenses(self):
        if not self.expenses:
            print("No expenses recorded yet.")
            return
        print("\n--- All Expenses ---")
        for i, exp in enumerate(self.expenses, start=1):
            print(f"{i}. {exp['date']} | {exp['category']} | ₹{exp['amount']} | {exp['description']}")

    def summary_by_category(self):
        summary = {}
        for exp in self.expenses:
            summary[exp["category"]] = summary.get(exp["category"], 0) + exp["amount"]
        print("\n--- Expense Summary by Category ---")
        for category, total in summary.items():
            print(f"{category}: ₹{total}")

    def export_to_csv(self, filename="expenses.csv"):
        with open(filename, mode="w", newline="") as file:
            writer = csv.DictWriter(file, fieldnames=["date", "category", "amount", "description"])
            writer.writeheader()
            writer.writerows(self.expenses)
        print(f"📂 Expenses exported to {filename}")


# Example usage
if __name__ == "__main__":
    tracker = ExpenseTracker()
    tracker.add_expense(500, "Food", "Lunch at restaurant")
    tracker.add_expense(1200, "Transport", "Cab ride")
    tracker.add_expense(300, "Entertainment", "Movie ticket")

    tracker.view_expenses()
    tracker.summary_by_category()
    tracker.export_to_csv()
