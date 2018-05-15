import UIKit
import GameplayKit


let MIN : UInt32 = 1
let MAX : UInt32 = 4
let arr = [1,2,3,4,5]

print("Before Shuffling Array is : ",arr)

// Shuffle an array

let shuffled_arr = GKRandomSource.sharedRandom().arrayByShufflingObjects(in: arr)

print("After Shuffling Array is : ",shuffled_arr)

// Genrate Random Number b/w 1 to 4

let random_number = arc4random_uniform(MAX)+MIN

print("Random Number is = ", random_number)


Run

Before Shuffling Array is :  [1, 2, 3, 4, 5]
After Shuffling Array is :  [2, 5, 4, 3, 1]
Random Number is =  3