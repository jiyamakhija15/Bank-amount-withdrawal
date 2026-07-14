amount-withdrawal-system
Balance = int(input("what is ur balance?"))
Withdraw = int(input("how much to withdraw?"))

if Balance >= Withdraw:
    print("transaction successfully")
else:
    print("insufficient balance")
