# Final Project: Data Structures and Algorithms

## Task 1: Common Players
Utilized a Hash Table (`std::unordered_set`) to achieve a runtime of $O(N + M)$. Storing the first array takes $O(N)$ time, and checking the second array against the set takes $O(M)$ time with $O(1)$ constant time lookups.

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <unordered_set>

struct Player {
    std::string first_name;
    std::string last_name;
    std::string team;
};

std::vector<std::string> find_common_players(const std::vector<Player>& sport1, const std::vector<Player>& sport2) {
    std::unordered_set<std::string> players_set;
    std::vector<std::string> common;

    for (const auto& p : sport1) {
        players_set.insert(p.first_name + " " + p.last_name);
    }

    for (const auto& p : sport2) {
        std::string full_name = p.first_name + " " + p.last_name;
        if (players_set.find(full_name) != players_set.end()) {
            common.push_back(full_name);
        }
    }
    return common;
}
```

## Task 2: Missing IntegerOptimization: 
Achieved $O(N)$ time and $O(1)$ space by using Gauss's formula for the sum of an arithmetic sequence. We calculate the expected sum of the complete sequence and subtract the actual sum of the array to find the missing integer in a single pass.

```cpp
#include <iostream>
#include <vector>

int find_missing_number(const std::vector<int>& arr) {
    long long n = arr.size();
    long long expected_sum = n * (n + 1) / 2;
    long long actual_sum = 0;
    
    for (int num : arr) {
        actual_sum += num;
    }
    
    return expected_sum - actual_sum;
}
```

## Task 3: Greatest Stock ProfitOptimization: 
Achieved $O(N)$ runtime by keeping track of the minimum price seen so far and dynamically updating the maximum potential profit during a single sequential pass through the array.

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int max_profit(const std::vector<int>& prices) {
    if (prices.empty()) return 0;
    
    int min_price = prices[0];
    int maximum_profit = 0;

    for (int price : prices) {
        maximum_profit = std::max(maximum_profit, price - min_price);
        min_price = std::min(min_price, price);
    }
    
    return maximum_profit;
}
```

## Task 4: Highest Product of Two NumbersOptimization: 
Achieved $O(N)$ runtime by tracking only the two largest positive numbers and the two smallest (most negative) numbers in a single pass, completely avoiding nested loops.

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <limits>

int highest_product(const std::vector<int>& arr) {
    if (arr.size() < 2) return 0;

    int max1 = std::numeric_limits<int>::min();
    int max2 = std::numeric_limits<int>::min();
    int min1 = std::numeric_limits<int>::max();
    int min2 = std::numeric_limits<int>::max();

    for (int num : arr) {
        if (num > max1) {
            max2 = max1;
            max1 = num;
        } else if (num > max2) {
            max2 = num;
        }

        if (num < min1) {
            min2 = min1;
            min1 = num;
        } else if (num < min2) {
            min2 = num;
        }
    }
    
    return std::max(max1 * max2, min1 * min2);
}
```

## Task 5: Sort TemperaturesOptimization: 
Achieved $O(N)$ sorting time by implementing a noncomparison Counting Sort. Because the domain of possible inputs is restricted between 97.0 and 99.0 within one decimal place, we map these bounded values to a fixed size array of 21 elements.

```cpp
#include <iostream>
#include <vector>
#include <cmath>

std::vector<float> sort_temperatures(const std::vector<float>& temps) {
    std::vector<int> counts(21, 0);

    for (float temp : temps) {
        int index = std::round((temp - 97.0f) * 10.0f);
        counts[index]++;
    }

    std::vector<float> sorted_temps;
    sorted_temps.reserve(temps.size());

    for (size_t i = 0; i < counts.size(); ++i) {
        while (counts[i] > 0) {
            sorted_temps.push_back(97.0f + (i / 10.0f));
            counts[i]--;
        }
    }
    
    return sorted_temps;
}
```

## Task 6: Longest Consecutive SequenceOptimization: 
Achieved $O(N)$ time by loading the array into a Hash Table (`std::unordered_set`). The inner sequence check is conditionally triggered only if $current_number-1$ is not present, meaning the total inner iterations across the entire loop are mathmatically bounded to $N$.
```cpp
#include <iostream>
#include <vector>
#include <unordered_set>
#include <algorithm>

int longest_consecutive_sequence(const std::vector<int>& arr) {
    std::unordered_set<int> nums(arr.begin(), arr.end());
    int max_length = 0;

    for (int num : nums) {
        if (nums.find(num - 1) == nums.end()) {
            int current_num = num;
            int current_length = 1;

            while (nums.find(current_num + 1) != nums.end()) {
                current_num += 1;
                current_length += 1;
            }
            
            max_length = std::max(max_length, current_length);
        }
    }
    
    return max_length;
}
```













