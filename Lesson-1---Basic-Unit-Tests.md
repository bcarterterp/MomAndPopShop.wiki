Branch: master

# Testing Overview

## What Is A Unit Test?
A unit test is a one test built around one specific functionality of an object. There are two other types of test (Integration Tests and UI Tests), but these will be shown at a later time. Unit tests are light weight and fast. If written correctly can build confidence in code and make development faster while being safe!

## What Are Good Things To Test?
Great candidates for unit tests are business logic. For example, not letting a user purchase an item if they don't have enough money. That is something we can (and will!) build a test around. Some things that aren't a great candidate for unit tests are: API calls, visual requirements, framework specific functionality (Android notification for example), etc. Writing a unit test should be quick to set up, quick to run, and quick to change! Because as we all know, requirements can change at any moment!


# Code Overview

## Items.kt
Lis of items with their name, cost, and item type

## Shop.kt
This is the representation of Mom and Pop's Shop, which has a list of items (initially empty).

### Variables:
**storeItems** - Map<Item, Int> - a map of the items in the shop, and the quantities of each.

### Methods:\n
**stockItems(Int)** - Sets the map of store items so that each item has the passed in amount

**buyItem**(Item, Shopper)- checks to see if an item is in the shop list. If it is, then reduce the count by 1, and call the passed in shopper's **buyItem(item)** method. Returns true or false depending if the transaction was successful

## Shopper.kt
This is the representation of a shopper. An initial amount of money can be passed in for **cash**.

### Variables:\n
**items** - Map<Item, Int> - a map of the items the shopper has, and the quantities of each.

**cash** - Int - the amount of money a user has

### Methods:\n
**buyItem**(Item) - adds the passed in item to the shoppers items, and reduces the cash amount by the item's cost

# The Tests!
For solutions view `ShopTestSolution.kt`