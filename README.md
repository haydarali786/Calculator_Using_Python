import ast
import operator
import tkinter as tk


def evaluate(node):
	operations = {
		ast.Add: operator.add,
		ast.Sub: operator.sub,
		ast.Mult: operator.mul,
		ast.Div: operator.truediv,
		ast.USub: operator.neg,
		ast.UAdd: operator.pos,
	}
	if isinstance(node, ast.Expression):
		return evaluate(node.body)
	if isinstance(node, ast.Constant) and isinstance(node.value, (int, float)):
		return node.value
	if isinstance(node, ast.BinOp) and type(node.op) in operations:
		return operations[type(node.op)](evaluate(node.left), evaluate(node.right))
	if isinstance(node, ast.UnaryOp) and type(node.op) in operations:
		return operations[type(node.op)](evaluate(node.operand))
	raise ValueError("Invalid expression")


def press(value):
	display.insert(tk.END, value)


def clear():
	display.delete(0, tk.END)


def calculate():
	try:
		result = evaluate(ast.parse(display.get(), mode="eval"))
		display.delete(0, tk.END)
		display.insert(tk.END, str(result))
	except (SyntaxError, ValueError, ZeroDivisionError, OverflowError):
		display.delete(0, tk.END)
		display.insert(tk.END, "Error")


root = tk.Tk()
root.title("Calculator")
root.configure(bg="gray")
root.resizable(False, False)

display = tk.Entry(root, font=("Arial", 24), justify="right", bd=8)
display.grid(row=0, column=0, columnspan=4, padx=10, pady=10, sticky="ew")

keys = [
	("7", 1, 0), ("8", 1, 1), ("9", 1, 2), ("/", 1, 3),
	("4", 2, 0), ("5", 2, 1), ("6", 2, 2), ("*", 2, 3),
	("1", 3, 0), ("2", 3, 1), ("3", 3, 2), ("-", 3, 3),
	("0", 4, 0), (".", 4, 1), ("+", 4, 2),
]

for text, row, column in keys:
	is_operator = text in ("/", "*", "-", "+")
	tk.Button(
		root, text=text, font=("Arial", 18),
		bg="white" if is_operator else "black" if text.isdigit() else "#444444",
		fg="black" if is_operator else "white",
		command=lambda value=text: press(value),
	).grid(row=row, column=column, padx=4, pady=4, ipadx=12, ipady=10, sticky="nsew")

tk.Button(root, text="C", font=("Arial", 18), bg="orange", fg="black", command=clear).grid(
	row=4, column=3, padx=4, pady=4, ipadx=12, ipady=10, sticky="nsew"
)
tk.Button(root, text="=", font=("Arial", 18), bg="white", fg="black", command=calculate).grid(
	row=5, column=0, columnspan=4, padx=4, pady=4, ipady=10, sticky="nsew"
)

root.mainloop()
