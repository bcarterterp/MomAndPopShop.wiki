Branch: unit-tests/lesson-one-the-basics

# Testing Overview

## What Is A Unit Test?
A unit test is a one test built around one specific functionality of an object. There are two other types of test (Integration Tests and UI Tests), but these will be shown at a later time. Unit tests are light weight and fast. If written correctly can build confidence in code and make development faster while being safe!

## What Are Good Things To Test?
Great candidates for unit tests are business logic. For example, not letting a user purchase an item if they don't have enough money. That is something we can (and will!) build a test around. Some things that aren't a great candidate for unit tests are: API calls, visual requirements, framework specific functionality (Android notification for example), etc. Writing a unit test should be quick to set up, quick to run, and quick to change! Because as we all know, requirements can change at any moment!

## How Many Should Be Written?
The perfect answer is as many as human possible. However, writing test for every single edge case you can thing of can get unruly depending on the complexity of the class. If the class is simple, try and cover 100%. Otherwise, look for what can get you the most bang for your bug. Which cases will the client care about more? How often will this case happen? These are some good questions to ask. Talk to your team is always a safe bet. Also if you find a bug in the code you have unit tested, write a test for that bug to make sure it never shows it's face again!

# Code Overview

## Items.kt
Lis of items with their name, cost, and item type

## Shop.kt
This is the representation of Mom and Pop's Shop, which has a list of items (initially empty).

### Variables:
`storeItems` - Map<Item, Int> - a map of the items in the shop, and the quantities of each.

### Methods:
`stockItems(Int)` - Sets the map of store items so that each item has the passed in amount

`buyItem(Item, Shopper)`- checks to see if an item is in the shop list. If it is, then reduce the count by 1, and call the passed in shopper's **buyItem(item)** method. Returns true or false depending if the transaction was successful

## Shopper.kt
This is the representation of a shopper. An initial amount of money can be passed in for **cash**.

### Variables:
`items` - Map<Item, Int> - a map of the items the shopper has, and the quantities of each.

`cash` - Int - the amount of money a user has

### Methods:
`buyItem(Item)` - adds the passed in item to the shoppers items, and reduces the cash amount by the item's cost

# The Tests!

Note: For solutions view `ShopTestSolution.kt`

`@Before` - this function will run before every test. This helps setting up so your tests are started the same way every time. Builds consistency!

`@Test` - this is the unit test that will be run.

## Test Walkthrough

The class under test will be the Shop class. That means each unit test should focus specifically on one certain functionality of this class. What is functionality? Think of it like this. There is a method that the shop has called `stockItems` where the inventory is updated based on quantity. That is one functionality. Now what happens when we call that method again with a different number? Having all items update to the new quantity is another functionality. We want to make sure we feel confident that our method does what it's suppose to, and nothing else.

Lets break down the first test:

```@Test
    fun testInitialInventory_stockItems_CorrectAmountOfItems() {
        assertThat(shop.storeItems.size).isEqualTo(0)
        shop.stockItems(3)
        val items = shop.storeItems
        assertThat(items.size).isEqualTo(6)
        assertThat(items[Item.Eggs]).isEqualTo(3)
        assertThat(items[Item.Bread]).isEqualTo(3)
        assertThat(items[Item.DogTreat]).isEqualTo(3)
        assertThat(items[Item.DogCollar]).isEqualTo(3)
        assertThat(items[Item.Marbles]).isEqualTo(3)
        assertThat(items[Item.Cards]).isEqualTo(3)
    }
```

First we want to make sure we know what our baseline is. So at the beginning of the test, we make sure the shop has no items. This will allow us to keep track of the inventory state in case we need to debug later. Next we call `stockItems` passing in 3. This is the method we are testing. The rest of the code is here to check and make sure we get what we expected from calling `stockItems`.

Now lets look at testing multiple calls to `stockItems`:

```@Test
    fun testRestockInventory_secondStock_stockIsHigher() {
        shop.stockItems(3)
        shop.stockItems(5)
        val items = shop.storeItems
        assertThat(items.size).isEqualTo(6)
        assertThat(items[Item.Eggs]).isEqualTo(5)
        assertThat(items[Item.Bread]).isEqualTo(5)
        assertThat(items[Item.DogTreat]).isEqualTo(5)
        assertThat(items[Item.DogCollar]).isEqualTo(5)
        assertThat(items[Item.Marbles]).isEqualTo(5)
        assertThat(items[Item.Cards]).isEqualTo(5)
    }
```

Since we already have a test that checks initially stocking the inventory, we don't need to test the beginning. Our previous test would fail if the functionality of initially stocking was incorrect. We want to make sure a test will fail based on the functionality we are currently testing (multiple calls). After we make a second call to `stockItems`, we then do our normal test check based on what we expect our results to be.

## Next Steps

Try and fill out tests for the function `buyItem`. The solutions are there is you get stuck. What other tests could you write?