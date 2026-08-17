# Stock Portfolio Tracker

stocks = {
    "AAPL": 180,
    "TSLA": 250,
    "GOOGLE": 150,
    "AMZN": 140,
    "MSFT": 300
}

total = 0

print("Available Stocks:")
for stock, price in stocks.items():
    print(stock, ":", price)

n = int(input("How many different stocks do you want to buy? "))

for i in range(n):
    name = input("Enter Stock Name: ").upper()

    if name in stocks:
        quantity = int(input("Enter Quantity: "))
        investment = stocks[name] * quantity
        total += investment
    else:
        print("Stock not found!")

print("\nTotal Investment Value =", total)

file = open("portfolio.txt", "w")
file.write("Total Investment = " + str(total))
file.close()

print("Result saved in portfolio.txt")

Task:2 stock portfolio Tracker
