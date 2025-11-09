x= float(input("Enter the input X=")) 
b= float(input("Enter the bias b=")) 
w= float(input("Enter the weight W=")) 
net=(w*x+b) 
print("\n\t*********** OutPut********") 
print(f"\nnet ={net}") 
if net < 0: 
    out=0 
elif 0 <= net <=1: 
    out=net 
else: 
    out=1 
print(f"output={out}")




//2


import math 
x=[] 
w=[] 
for i in range(3): 
    x.append(float(input(f"Enter input x[{i+1}]:"))) 
    w.append(float(input(f"Enter weight x[{i+1}]:"))) 
b = float(input("Enter bias b:")) 
net=sum(x[i] *w[i] for i in range(3)) +b 
print(f"\nNet input:net={net:.4f}") 
binary_output=1/(1+math.exp(-net)) 
bipolar_output=math.tanh(net/2) 
print("\n\t*****Sigmoid Output*****") 
print(f"Binaryn Sigmodial output (0 to 1)={binary_output:.4f}") 
print(f"Bipolar Sigmodial output (-1 to 1)={bipolar_output:.4f}")
