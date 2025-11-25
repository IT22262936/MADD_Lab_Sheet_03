```swift
//Excercise 04

//
//  main.swift
//  Lab3
//
//  
//

import Foundation

// MARK: - 1. Function to return shortest and longest strings from an array

func findShortestAndLongestStrings(in array: [String]) -> (shortest: String, longest: String)? {
    guard !array.isEmpty else { return nil }

    var shortest = array[0]
    var longest = array[0]

    for str in array {
        if str.count < shortest.count {
            shortest = str
        }
        if str.count > longest.count {
            longest = str
        }
    }
    return (shortest, longest)
}

// MARK: - 2. Function using inout parameters to assign shortest and longest strings

func findShortestAndLongestStringsInout(in array: [String], shortest: inout String, longest: inout String) {
    guard !array.isEmpty else {
        shortest = ""
        longest = ""
        return
    }

    shortest = array[0]
    longest = array[0]

    for str in array {
        if str.count < shortest.count {
            shortest = str
        }
        if str.count > longest.count {
            longest = str
        }
    }
}

// MARK: - 3. Function using variadic parameters instead of array

func findShortestAndLongestStringsVariadic(_ strings: String...) -> (shortest: String, longest: String)? {
    guard !strings.isEmpty else { return nil }

    var shortest = strings[0]
    var longest = strings[0]

    for str in strings {
        if str.count < shortest.count {
            shortest = str
        }
        if str.count > longest.count {
            longest = str
        }
    }
    return (shortest, longest)
}

let testStrings = ["Swift", "is", "awesome", "fun", "a"]

if let result = findShortestAndLongestStrings(in: testStrings) {
    print("Shortest: \(result.shortest), Longest: \(result.longest)")
}

var shortestStr = ""
var longestStr = ""
findShortestAndLongestStringsInout(in: testStrings, shortest: &shortestStr, longest: &longestStr)
print("Using inout -> Shortest: \(shortestStr), Longest: \(longestStr)")

if let result = findShortestAndLongestStringsVariadic("One", "Two", "Three", "A") {
    print("Variadic -> Shortest: \(result.shortest), Longest: \(result.longest)")
}

```
