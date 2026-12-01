.PHONY: all run clean
CXX = g++
CXXFLAGS = -Wall -std=c++17 -O2
all: run
main: MainProgram.cpp functions.hpp
	$(CXX) $(CXXFLAGS) MainProgram.cpp -o main
run: main
	./main
clean:
	rm -f main main.exe *.o
