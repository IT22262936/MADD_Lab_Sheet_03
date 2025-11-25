```swift
// Excercise05 answer
import Foundation

// MARK: - Overloaded Functions

func display(no: Int) {
    print("Function called: display(no: Int)")
    print("Value: \(no)")
}

func display(anotherNo: Int) {
    print("Function called: display(anotherNo: Int)")
    print("Value: \(anotherNo)")
}

func display(no: Double) {
    print("Function called: display(no: Double)")
    print("Value: \(no)")
}

func display(_ no: Double) {
    print("Function called: display(_ no: Double)")
    print("Value: \(no)")
}

// MARK: - Test Calls

display(no: 42)             // Calls display(no: Int)
display(anotherNo: 99)      // Calls display(anotherNo: Int)
display(no: 3.14)           // Calls display(no: Double)
display(2.718)              // Calls display(_ no: Double)

```
