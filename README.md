# Wikipedia Link Paths

A CS 225 team project that models Wikipedia article links as a directed graph and explores routes between articles. The C++ code includes a shortest-path routine, a breadth-first traversal, and an implementation of Yen's path-finding approach. A small built-in graph provides a quick demonstration, and a scraped CSV dataset is included under `src/CSV/`.

Team: Aashish Subramanian, Aditya Patel, Ved Eti, and Soumil Gupta. [Project video](https://www.youtube.com/watch?v=raphAr1lRiI).

## Run the demonstration

With a C++17 compiler, run these commands from the repository root:

```sh
clang++ -std=c++17 'src/C++/main.cpp' -o /tmp/wikipedia-paths
/tmp/wikipedia-paths
```

The program prints routes from Paris to Candy using the built-in graph. Its Yen's routine can return duplicate paths, so the output should be treated as a coursework demonstration rather than a guarantee of unique shortest paths.

## Dataset and tests

`src/CSV/Dataset.csv` is committed along with a zip copy. `parsing2()` reads it using a path relative to a build directory directly beneath the repository root. It takes substantially longer than the built-in graph. To use it, change the call in `src/C++/main.cpp` and run the program from that build directory. The Python scraper in `src/Python/` was used to collect data and is not needed for the demonstration.

The CMake configuration builds `main` and the Catch2 test suite. It requires CMake and Catch2; the historical Dockerfile references the course's `fa22` container. From a clean build directory directly under the repository root, run `cmake ..`, `cmake --build .`, and `./test`. The checked-in build directories contain old generated files and are not portable.
