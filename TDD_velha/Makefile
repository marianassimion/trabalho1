CXX = g++
CXXFLAGS = -std=c++17 -Wall -I/usr/local/include

# Nome do binário final
TARGET = testa_velha

# Fontes e objetos
SRCS = velha.cpp testa_velha.cpp
OBJS = $(SRCS:.cpp=.o)

all: $(TARGET)
	./$(TARGET)

$(TARGET): $(OBJS)
	$(CXX) $(CXXFLAGS) -o $@ $^

%.o: %.cpp
	$(CXX) $(CXXFLAGS) -c $<

test: $(TARGET)
	./$(TARGET)

cpplint:
	cpplint --exclude=catch.hpp *.*

cppcheck:
	cppcheck --enable=warning .

gcov: $(SRCS)
	$(CXX) $(CXXFLAGS) -fprofile-arcs -ftest-coverage -o $(TARGET) $(SRCS)
	./$(TARGET)
	gcov *.cpp

valgrind: $(TARGET)
	valgrind --leak-check=yes --log-file=valgrind.rpt ./$(TARGET)

clean:
	rm -f $(TARGET) *.o *.gc* *.rpt
