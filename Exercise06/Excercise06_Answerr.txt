```swift
// Excercise06 answer
import Foundation

// MARK: - Arithmetic Functions

func add(no1: Int, no2: Int) -> Double {
    print("Calling: add")
    return Double(no1 + no2)
}

func mul(no1: Int, no2: Int) -> Double {
    print("Calling: mul")
    return Double(no1 * no2)
}

func div(no1: Int, no2: Int) -> Double {
    print("Calling: div")
    // Avoid division by zero
    guard no2 != 0 else {
        print("Error: Division by zero")
        return Double.nan
    }
    return Double(no1) / Double(no2)
}

func sub(no1: Int, no2: Int) -> Double {
    print("Calling: sub")
    return Double(no1 - no2)
}

// MARK: - Higher Order Function

func calcFunc(_ operation: (Int, Int) -> Double, no1: Int, no2: Int) -> Double {
    return operation(no1, no2)
}

// MARK: - Test Calls

print("Result:", calcFunc(add, no1: 10, no2: 20))  // 30.0
print("Result:", calcFunc(mul, no1: 10, no2: 20))  // 200.0
print("Result:", calcFunc(div, no1: 10, no2: 20))  // 0.5
print("Result:", calcFunc(sub, no1: 10, no2: 20))  // -10.0


```
