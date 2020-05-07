# The Hurdles of Third Party
One of the biggest challenges of testing is overcoming frameworks and third party libraries. These additional code packages help in making developing simpler and faster, but they are what we call dependencies. Our code relies on these additions in order to fulfill the functionality we desire. Some examples of dependencies are: network calls, database interactions, device specific frameworks (like the Context in Android). At first it might seem like a huge task to write a test while still abiding by some of them. However, with the some minor code changes, and help from a testing library called Mockito, we can make quick work of it!

# Code Overview
Some code changes have been made from the last lesson. Last lesson, the show was in chard of updating its inventory. Now, as in most real world examples, the shop needs to get the inventory from a warehouse. In code this takes the shape of the shop asking their warehouse for items to stock the store. One minor issue is that in production code the Warehouse we use takes time to do the tasks it needs to do (we just make the warehouse wait some time before returning a value). Those tasks aren't really related to any of our code aside from the fact that we have to wait for the warehouse to pass back the items. Now the warehouse has become a dependency that our code needs in order to fulfill functionality.

# Wrapping A Dependency
Wrapping a dependency is a method we use in order to get around the things we have no control over. As you can see instead of passing a `WarehouseImpl` into the `Shop`, we instead make `WarehouseImpl` implement the interface `Warehouse` and pass that interface to the `Shop`. This allows the shop to only care that it has on object that follows the structure of warehouse and cares not about how the warehouse object actually works.  This leads us to the next step.

# Passing In A Fake Dependency
Now that we can pass in any object that implements the `Warehouse` interface, we have more control over our tests. For instance we can make a new Warehouse in our tests, add the methods required of the interface, but then return anything we wanted. This can get a bit cumbersome if the warehouse needs to do different things for different tests. We would have to make a new type of warehouse for every type of new test functionality. Enter Mockito!

# Mockito
Mockito allows us to make a stub object based on a class or interface, and change it's functionality on the fly, without having to write a new class. It has a ton of functionality, but we will only be using a couple of pieces for this lesson. If you want to learn more, you should check out [the website] (https://site.mockito.org/). Here is a quick rundown:

Mockito.mock(class or interface) - This will make a stub object, of which you have complete control over how it responds (queue evil laughter)

Mockito.when(mockObject.someMethod).thenReturn(something) - If at any time the mock object has the specified method called, then it will return the item passed. If your code calls a method of a mocked class and you haven't mocked out the method, your code will crash. Only non-void methods need to be mocked.

# Test Walkthrough
Let's put this information to the test. As you can see in the setup method we have created a mock stub of the Warehouse interface, and passed that into the Shop class. We now need to rewrite some of our tests to take into account the use of a warehouse.

```
@Test
    fun testInitialInventory_stockItems_CorrectAmountOfItems() {
        val stockMap = Item.singleList.map { it to 3 }.toMap()
        Mockito.`when`(warehouse.getRestock(3)).thenReturn(stockMap)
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
As you can see we are using the when method to pass back the stock map when the Warehouse is asked for it. Take note that if any number other than 3 was passed into the getStock method of the warehouse, the code would crash. This is because you need to be very specific on what your mock is responding to. There are ways to get around this, but won't be covered until a later lesson.
