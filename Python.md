# Building

RSiDX includes a makefile. To make, open the terminal and type 


`git clone https://github.com/RubenSystems/RSvIDX.git`
`cd RSvIDX`
`mkdir bin`
`make`


this will generate a .so file in /bin. You can copy the bin folder and the rsvidx.py file to your project. 


# Usage 
This is example usage covering all the features. 


`x = Similarity("working_data/test", 2, 10)`

`x.generate()`

`x.add([1,2], "hello")`

`for i in x.get([1.1, 2.2]):`
	`print(i)`
