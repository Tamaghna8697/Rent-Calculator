# Rent-Calculator
##Inputs we need from the user
#Total Rent
#Total Food order
#Electricity unit spend
#Charge per unit
#Total no.of persons living in a room

##Output
#Total amount you have spend

rent =int(input("Enter your room rent="))
food=int(input("Enter your food expenses ="))
electricity=int(input("Enter your electricity expenses ="))
charge_per_unit=int(input("Enter your charge per unit expenses ="))
persons=int(input("Enter the no.of persons  living in room ="))
furniture_nd_equipments=int(input("Enter total  rental expenses of furniture nd equipments ="))
bill= electricity * charge_per_unit
total= (food+rent+furniture_nd_equipments+bill)//persons
print("Each persons will pay=",total)
