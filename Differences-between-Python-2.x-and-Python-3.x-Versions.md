Important differences between Python 2.x and Python 3.x

1.Division Operator
  In Python 2.x, if division operator is applied on two integers, the result is always an integer.
     ex : 5/2 = 2
 Whereas in Python 3.x, it results in a float value 
.    ex : 5/2 = 2.5


2. Print function
  Python 2.x : print"Hello world"
  Python 3.x : print("Hello World") -- Parenthesis are mandatory in Python 3.x. 
 print changed to print()

3. In Python 3 strings are stored as Unicodes whereas in Python 2 they are stored as ASCII values. Unicodes have a huge range including emojis, roman letters etc

4. _future_ module.
#code written in Python 2.x version

  from _future_ import division
    print 8/5
    print("Hello")

output: 1.6 
        Hello 
  Works fine since we used _future_ module

