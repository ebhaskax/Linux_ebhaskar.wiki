Basic of python will be covered in this wiki

# Dictionary

* collection of key-value pairs. 
* known as maps or associative arrays.
* key values are unique . different keys may have same values
* mutable . we add/delete/modify 
* can be nested


###  declaration 
a=dict()

b={"1":"bhaskar,"2":"pooji,"3":"deepika}

list=[1,2,3,4,5]
e=dict.fromkeys(list,25)

c={}

### Accessing the elements
print b['1']  # access by the key 

iteration types 
#over key-value pairs
for i , j in b.items()
    print(i,j)

#over keys
for i in b.keys():
    print i

#over values
for i in b.values():
    print i 

### builtin methods