# -piggy-bank
import json
import os
from typing import List, Dict, Union

class Goal:
    def init(self, name: str, total_amount: float, category: str,
             current_balance: float = 0.0, status: str = "в процессе"):
        self.name = name
        self.total_amount = total_amount
        self.current_balance = current_balance
        self.category = category
        self.status = status

    def update_balance(self, amount: float):
        if self.current_balance + amount <= self.total_amount:
            self.current_balance += amount
            self._check_status()
            return True
        print(f"[ВНИМАНИЕ] Пополнение превышает итоговую сумму цели '{self.name}'.")
        return False

    def _check_status(self):
        if self.current_balance >= self.total_amount:
            self.status = "выполнена"
            print(f"[УВЕДОМЛЕНИЕ] Цель '{self.name}' достигнута!")

    def get_progress_percent(self) -> float:
        return (self.current_balance / self.total_amount) * 100 if self.total_amount > 0 else 0.0

    def to_dict(self) -> Dict:
        return self.dict

class PiggyBankApp:
    def init(self, data_file='piggy_bank_simple_data.json'):
        self.data_file = data_file
        self.goals: List[Goal] = []
        self.categories = ["Путешествия", "Техника", "Здоровье", "Образование", "Прочее"]
        self.load_goals()

    def load_goals(self):
        if os.path.exists(self.data_file):
            try:
                with open(self.data_file, 'r', encoding='utf-8') as f:
                    data = json.load(f)
                    self.goals = [Goal(**g) for g in data]
            except json.JSONDecodeError:
                pass

    def save_goals(self):
        with open(self.data_file, 'w', encoding='utf-8') as f:
            json.dump([g.to_dict() for g in self.goals], f, ensure_ascii=False, indent=4)

    def run(self):
        while True:
            print("\nМЕНЮ (Базовый уровень):")
            print("1. Посмотреть цели")
            print("2. Добавить цель")
            print("3. Пополнить баланс")
            print("4. Удалить цель")
            print("5. Выход")
            choice = input("> Ваш выбор: ")

            if choice == '1':
                self.view_goals()
            elif choice == '2':
                self.add_goal()
            elif choice == '3':
                self.update_balance_menu()
            elif choice == '4':
                self.delete_goal()
            elif choice == '5':
                self.save_goals();
                print("Пока!")
                break
            else:
                print("Неверный ввод.")
    def add_goal(self):
        try:
            name = input("Название: ")
            total = float(input("Сумма: "))
            print(f"Категории: {', '.join(self.categories)}")
            cat = input("Категория: ") or "Прочее"
            self.goals.append(Goal(name, total, cat))
            self.save_goals()
        except ValueError:
            print("[ОШИБКА] Неверный формат суммы.")

    def view_goals(self):
        if not self.goals: print("Целей нет.")
        for i, g in enumerate(self.goals):
            print(
                f"{i + 1}. {g.name} | {g.current_balance:.0f}/{g.total_amount:.0f} ({g.get_progress_percent():.1f}%) | {g.status}")
        self.display_overall_progress()

    def update_balance_menu(self):
        self.view_goals()
        try:
            idx = int(input("Номер цели: ")) - 1
            amount = float(input("Сумма пополнения: "))
            if 0 <= idx < len(self.goals):
                self.goals[idx].update_balance(amount)
                self.save_goals()
        except (ValueError, IndexError):
            print("[ОШИБКА] Неверный ввод.")

    def delete_goal(self):
        self.view_goals()
        try:
            idx = int(input("Номер цели для удаления: ")) - 1
            if 0 <= idx < len(self.goals):
                del self.goals[idx]
                self.save_goals()
        except (ValueError, IndexError):
            print("[ОШИБКА] Неверный ввод.")

    def display_overall_progress(self):
        if not self.goals: return
        total = sum(g.total_amount for g in self.goals)
        current = sum(g.current_balance for g in self.goals)
        if total > 0:
            print(f"--- ОБЩИЙ ПРОГРЕСС: {(current / total) * 100:.1f}% ---")


if __name__ == "__main__":
    app = PiggyBankApp()
    app.run()
