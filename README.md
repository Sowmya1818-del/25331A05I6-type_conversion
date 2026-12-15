# 25331A05I6-type_conversion
a=10
b=29.3
c='25'
d="Sowmya"

print("Integer value=",a,type(a))
print("Float value=",b,type(b))
print("String value=",c,type(c))
print("String value=",d,type(d))

print("\nAfter type conversion:")
print("Integer to float=",float(a),type(float(a)))
print("Float to integer=",int(b),type(int(b)))
print("String to integer=",str(c),type(str(c)))
print("Integer to string=",str(a),type(str(a)))
print("Integer to complex=",complex(a),type(complex(a)))
print("Integer to bool=",bool(a),type(bool(a)))
print("String to list=",list(d),type(list(d)))
print("list to tuple=",tuple([1,2,3]),type(tuple([1,2,3])))
print("list to set=",set([1,2,3,2]),type(set([1,2,3,2])))
print("String to float=",float(c),type(float(c)))
