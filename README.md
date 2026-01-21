# Artur Yurdamian
Бібліотека функцій для генерації випадкових чисел (класичний і C++11)
#include <random>

int randomIntModern(int min, int max)
{
    static std::mt19937 gen(42); // фіксований seed
    std::uniform_int_distribution<int> dist(min, max);
    return dist(gen);
}
#include <iostream>
#include <random>

int randomIntModern(int min, int max);

int main()
{
    int x = randomIntModern(1, 10);
    std::cout << "Випадкове число: " << x << std::endl;

    return 0;
}
#ifndef RANDOM_UTILS_H
#define RANDOM_UTILS_H

int randomIntClassic(int min, int max);
int randomIntModern(int min, int max);

#endif
#include "random_utils.h"
#include <cstdlib>
#include <ctime>
#include <random>

int randomIntClassic(int min, int max)
{
    return min + rand() % (max - min + 1);
}

int randomIntModern(int min, int max)
{
    static std::mt19937 gen(42);
    std::uniform_int_distribution<int> dist(min, max);
    return dist(gen);
}
